# Domains, Promotion, Rollbacks, and Deployment Protection

> **Production is just a pointer**: shipping, reverting, and gating access are all alias operations over frozen artifacts — not mutations to a running server.

**Tier:** Advanced  ·  **Lesson handle:** Attach a custom domain, promote a deployment, perform an instant rollback, and protect preview URLs — then explain why rollback is instantaneous and what it does and does not restore.

---

## Intuition

Imagine a museum that prints exhibition catalogs. Each catalog is frozen the moment it goes to press — you cannot go back and change a word. The museum keeps every printed catalog in a vault, numbered by print run. What changes is which catalog sits in the display case at the front desk.

When the front desk swaps catalog #47 for catalog #48, visitors see new content instantly. If #48 has an error, the curator walks back to the vault, pulls #47, and puts it back in the display case. The swap takes seconds. No new printing required.

Vercel works exactly this way. Every deployment is a frozen artifact in the vault. Your domain name — `example.com` — is the display case. "Deploying to production" means pointing the display case at a new artifact. "Rolling back" means pointing it at an older one. The vault never changes; only the pointer does.

This is why the entire lesson reduces to one idea: **production operations on Vercel are alias operations.** Understand that, and custom domains, instant rollback, promotion, and deployment protection all fall out as natural consequences.

---

## What's Actually Happening

### The alias layer

Every Vercel deployment gets an immutable URL — something like `my-app-abc123xyz.vercel.app`. That URL is permanent. It refers to exactly one frozen artifact and will keep working forever (or until you explicitly delete the deployment). It is not production; it is merely a deployment.

Production is a named alias — your custom domain — that the Vercel routing layer maps to whichever deployment is currently designated as live. The routing layer maintains this mapping in its global edge network. When you "deploy to production," Vercel updates that mapping. When you "roll back," Vercel updates that same mapping again, this time to a different target. Nothing about the underlying artifacts changes.

### How domain assignment works under the hood

When you add a domain to a Vercel project, you are telling Vercel's routing infrastructure: "traffic arriving for this hostname belongs to this project." From that point on, every time a deployment in that project is promoted to production, Vercel automatically updates the routing table to point the domain at the new artifact.

DNS makes this concrete. For an apex domain (`example.com`), your registrar's DNS zone holds an **A record** pointing to a Vercel anycast IP address. Anycast means the same IP is announced from dozens of edge locations; whoever is closest answers. For subdomains (`www.example.com`, `api.example.com`), you use a **CNAME record** pointing to a project-specific Vercel hostname (Vercel's infrastructure generates one per project, in the form `d1d4fc829fe7bc7c.vercel-dns-017.com` — the exact value is shown in the dashboard). Wildcard domains (`*.example.com`) must use the nameserver method, which delegates your entire zone to Vercel's DNS, giving the platform full control.

Why can't apex domains use CNAMEs? DNS RFC 1034 forbids CNAME records at the zone apex because that node must also carry NS records (and usually MX records for email). Vercel works around this with anycast IPs — the IP is stable from your perspective, and Vercel routes behind it.

DNS propagation takes time — up to 24 hours for record changes to be visible globally, 24–48 hours for nameserver delegation. This is the one operation in Vercel that is not instantaneous. Once propagation is complete, however, all subsequent alias swaps (promotion, rollback) take effect at the routing layer without any DNS change.

### Promotion: raising a preview to production

By default, every merge to your production branch triggers a build and automatically promotes the result to production. This is the standard loop from Lesson 1. But promotion can also be done manually — pointing the production alias at any deployment in the project's history, regardless of branch.

Manual promotion is useful when:
- A deployment was built from a feature branch and you want to ship it before merging.
- You want to test a specific build in production (perhaps from a deploy hook or the Vercel CLI) without changing the Git state.
- You are recovering from an incident and promoting a known-good artifact directly.

CLI command: `vercel promote <deployment-id-or-url>`. This promotes the target deployment to production and re-enables auto-assignment, so subsequent pushes to the production branch go live normally.

### Instant Rollback: alias swap, not rebuild

Instant Rollback reassigns your production domain to an earlier deployment. Because the target deployment is already built and sitting in Vercel's artifact store, no build happens. The routing table update propagates across the edge in seconds. From a user's perspective, they immediately start hitting the older artifact.

**What rollback restores:**
- The exact compiled output of the older build: all static assets, all function code, all routing configuration.
- The behavior your users experienced when that deployment was previously live.

**What rollback does not restore:**
- Environment variable values. Environment variables are baked into a deployment at build time (for build-time variables like `NEXT_PUBLIC_*`) or read from project settings at runtime. If you changed an environment variable between the original deployment and now, rolling back does not revert those variable values to what they were then. The old code runs, but it may read different configuration than it originally did. This is the most common source of post-rollback incidents. (See Lesson 7 for a deep treatment of build-time versus runtime env vars.)
- External state: database rows written, emails sent, cache entries set by the newer deployment. Rollback is an alias swap, not a time machine.
- Secrets rotated in your secrets manager. If you rotated an API key between deployments, the old code will use whatever the current value is in your secrets store.

**Plan depth:** On the Hobby plan, you can roll back to the immediately previous production deployment. On Pro and Enterprise plans, all deployments that have previously served production traffic are eligible — there is no fixed cap on how far back you can go, only the depth of your deployment history. Check current documentation for any plan-specific limits.

**The "pinned" state:** After an instant rollback, Vercel disables automatic promotion of new production-branch deployments. This is intentional — it prevents a new push from overwriting your carefully chosen rollback target before you have diagnosed and fixed the problem. Your project enters a pinned state. You can see this in the dashboard as a banner indicating auto-assignment is disabled. To restore normal behavior, either click "Undo Rollback" (which promotes the most recent deployment and re-enables auto-assignment) or run `vercel promote <some-deployment>`, which promotes that specific deployment and also re-enables auto-assignment.

```mermaid
stateDiagram-v2
    [*] --> AutoAssign
    AutoAssign --> AutoAssign: merge to main <br/> new deployment auto-promoted
    AutoAssign --> Pinned: Instant Rollback
    Pinned --> AutoAssign: Undo Rollback or vercel promote
```
*A rollback doesn't just move the pointer — it also pauses auto-assignment until you explicitly resume it.*

### Deployment Protection: gating access to non-production URLs

By default, every preview URL (`my-app-git-feature-xyz.vercel.app`) is publicly accessible. This is fine for many teams, but production workflows often require restricting who can see a preview — for QA, compliance, or simply to prevent search engines from indexing staging content.

Vercel offers several protection methods, which can be layered:

**Vercel Authentication** (all plans): Redirects unauthenticated visitors to a Vercel login page. Only users who are logged into Vercel and have access to your team can view the deployment. If a visitor is already logged in, Vercel authenticates them automatically — no friction for the team, a hard wall for everyone else. This is the recommended default for preview protection.

**Password Protection** (Enterprise, or with Advanced Deployment Protection add-on on Pro): Presents a password prompt. Visitors enter a shared password to gain access. Simpler than SSO, but the password must be rotated manually and cannot be scoped per-user.

**Trusted IPs** (Enterprise only): Returns a 404 for requests from IP addresses outside an allowlist of IPv4 addresses and CIDR ranges. Useful for environments accessed only through a corporate VPN or a known proxy.

**Passport** (newer feature — check current plan availability): Delegates authentication to an OpenID Connect-compatible identity provider (Okta, Auth0, etc.). Visitors authenticate through your IdP rather than through Vercel directly. Useful when you already operate an IdP and want a single authentication surface.

**Trusted Sources**: Allows other Vercel projects or external services to access protected deployments by presenting a short-lived OIDC token. Useful for service-to-service access in a microservices deployment where one project needs to call another's protected preview URL.

### Bypassing protection legitimately

Protection that blocks your own CI/CD pipeline is counterproductive. Vercel provides structured bypass mechanisms:

**Protection Bypass for Automation**: A special token you generate per project. When a request includes this token (as a header or query parameter), Vercel skips all protection checks. Treat this token as a secret — rotate it if it leaks.

**Shareable Links**: Generate a signed URL for a specific branch deployment. Users with this link can view the deployment and leave comments (if team feedback is enabled) without needing a Vercel account. The link is scoped to a specific deployment or branch and does not grant broader access.

**Deployment Protection Exceptions**: Whitelist specific preview domains so that they are permanently public despite project-wide protection being enabled. Useful if one branch deployment (e.g., a public staging site) needs to be openly accessible while all others remain gated.

**OPTIONS Allowlist**: Allows CORS preflight requests to bypass protection, so external clients can make cross-origin requests to protected deployments during development without full authentication.

---

## The Workflow (copy this)

### Part A — Attach a custom domain

1. Go to your project in the Vercel dashboard → **Settings** → **Domains**.
2. Type your domain (e.g., `example.com` or `www.example.com`) and click **Add**.
3. Vercel displays the DNS record you need to create:
   - Apex domain → **A record** pointing to the provided anycast IP.
   - Subdomain → **CNAME record** pointing to your project's unique Vercel hostname.
4. Log in to your domain registrar's DNS management console and create the record exactly as shown.
5. Return to the Vercel dashboard. The domain card shows a pending state while Vercel polls for propagation. This typically resolves within minutes to a few hours; full global propagation can take up to 24 hours.
6. Once verified, Vercel automatically provisions a TLS certificate (via Let's Encrypt) and HTTPS is live.

To assign the same domain to a specific environment (e.g., `staging.example.com` → Preview, `example.com` → Production): go to **Settings** → **Domains**, click the gear icon on the domain, and choose the target environment.

CLI path: `vercel domains add example.com` adds the domain to the team; then `vercel alias <deployment-url> example.com` assigns it to a specific deployment.

### Part B — Promote a preview to production

**Via dashboard:**
1. Open **Deployments** in your project.
2. Find the preview deployment you want to promote.
3. Click the three-dot menu → **Promote to Production**.
4. Confirm the dialog. Vercel swaps the production alias instantly.

**Via CLI:**
```bash
vercel promote <deployment-id-or-url> --yes
```
The `--yes` flag skips the confirmation prompt (useful in scripts). The `--timeout` flag (default: 3 minutes) controls how long the command waits for confirmation that the promotion completed.

Check promotion status: `vercel promote status [project-name]`

### Part C — Perform an instant rollback

**Via dashboard:**
1. Open **Deployments**.
2. Find the deployment you want to revert to (it must have previously served production traffic).
3. Click the three-dot menu → **Instant Rollback**.
4. Confirm. The production domain is immediately re-aliased.
5. Note the banner: "Auto-assignment is disabled." Do not push new code yet; investigate the incident first.
6. When ready to resume normal deploys, click **Undo Rollback** or run `vercel promote <fixed-deployment>`.

**Via CLI:**
```bash
# Roll back to the immediately previous production deployment
vercel rollback

# Roll back to a specific deployment
vercel rollback <deployment-id-or-url> --yes

# Check rollback status
vercel rollback status [project-name]
```

### Part D — Protect preview deployments

1. Go to **Settings** → **Deployment Protection**.
2. Toggle on **Vercel Authentication** for preview deployments. All preview URLs now require Vercel login.
3. (Optional) Enable **Password Protection** if you need external stakeholders (non-Vercel users) to access previews via a shared password.
4. To allow CI/CD to still access protected deployments: go to the **Protection Bypass for Automation** section, generate a token, and store it as a secret in your CI environment. Pass it as the `x-vercel-protection-bypass` header or `_vercel_skip_protection` query parameter in automated requests.
5. To share a specific preview with an external stakeholder: go to the deployment detail page → **Share** → generate a **Shareable Link**. Send the link; the recipient can view the deployment without a Vercel account.

---

## Produce the Artifact

### Domain checklist (fill in for your project)

```
Project: ___________________________
Production domain: _________________
DNS provider (registrar): __________

[ ] Added domain in Vercel dashboard (Settings → Domains)
[ ] Created DNS record at registrar:
    Type: [ ] A (apex)  [ ] CNAME (subdomain)  [ ] Nameservers (wildcard)
    Name: _________________________
    Value: ________________________  (copied exactly from Vercel dashboard)
[ ] Domain verified in Vercel dashboard (green checkmark)
[ ] TLS certificate provisioned (HTTPS works in browser)
[ ] Domain assigned to correct environment (Production / Preview / Development)
```

### Rollback decision tree (annotate and save with your runbook)

```
INCIDENT: production is broken
    |
    v
Is the bad behavior in the deployment artifact?
(wrong code, missing file, bad function output)
    |
    +-- YES --> Instant Rollback to last known-good deployment
    |               -> note: env vars will NOT be reverted
    |               -> note: auto-assignment pauses; resume deliberately
    |
    +-- NO  --> Is it an environment variable?
                    |
                    +-- YES --> Fix in Settings → Environment Variables
                    |           (no rollback needed; takes effect on next deploy
                    |            or immediately for runtime-only vars)
                    |
                    +-- NO  --> Is it external state (DB, cache, third-party)?
                                    -> Rollback cannot help. Treat as data incident.
```

### Deployment protection matrix (fill in per project)

| Environment | Vercel Auth | Password | Trusted IPs | Notes |
|-------------|-------------|----------|-------------|-------|
| Production  | Off         | Off      | Off         | Public by design |
| Preview     | On          | Off      | Off         | Team-only access |
| Staging     | On          | On       | Off         | Shared with external QA |
| CI bypass   | —           | —        | —           | Use Protection Bypass token |

---

## Pitfalls

**Pitfall 1: Expecting rollback to revert environment variables.**
The most common post-rollback incident. You changed an env var between deployments. You roll back the code. The old code runs with the new env var value. Fix: if an env var change was part of the incident, revert it manually in Settings → Environment Variables before or immediately after rolling back. For build-time variables, you will need a rebuild to bake the reverted value into the artifact — a rollback alone is not sufficient.

**Pitfall 2: Pushing to the production branch immediately after rollback.**
Auto-assignment is disabled after a rollback. That push will build successfully and appear in the Deployments list, but it will not go live automatically. You may think the rollback "wore off" and push again, accumulating deployments that are silently not promoted. Fix: always check for the auto-assignment banner before pushing after an incident. Resume deliberately with `vercel promote` or "Undo Rollback."

**Pitfall 3: Using a CNAME for an apex domain.**
Some registrars will accept this configuration but produce unpredictable behavior (no MX records work, NS records may be shadowed). Fix: always use an A record for apex domains. If your registrar supports ALIAS or ANAME records (a registrar-specific extension that resolves CNAME semantics at the apex), those also work. When in doubt, switch to the Vercel nameserver method.

**Pitfall 4: Expecting DNS changes to be instant.**
You updated the A record, came back 30 seconds later, and the domain is still hitting your old host. Fix: DNS propagation is a protocol reality, not a Vercel limitation. The Vercel dashboard accurately shows verification status; use it as your ground truth rather than testing from your local machine (which may have the old value cached). Use a tool like `dig @8.8.8.8 example.com A` to query Google's resolver directly and bypass your local cache.

**Pitfall 5: Sharing the Protection Bypass token publicly.**
The bypass token grants full unauthenticated access to protected deployments. If it ends up in a public repo, a build log, or a Slack message, anyone can use it. Fix: treat the token as a secret. Store it in your CI's secret vault (not in environment variables that might be echoed). Regenerate it immediately if you suspect leakage; the old token is invalidated when a new one is generated.

**Pitfall 6: Forgetting that rollback depth depends on plan.**
On Hobby, you can only roll back one step — to the immediately previous production deployment. If you need to roll back two or three releases, you are out of options on Hobby. Fix: either upgrade to Pro, or use `vercel promote` to manually promote a specific older deployment URL (which you have to find in the Deployments list). The promotion path works regardless of plan because it is not technically a "rollback" — it is a fresh promotion.

**Pitfall 7: Protecting production with Vercel Authentication accidentally.**
Vercel Authentication gates access to users with Vercel accounts. If you enable it on the Production environment, your actual users — who are not on your Vercel team — will hit a login wall. Fix: in Settings → Deployment Protection, scope protection to Preview (and optionally Development) only. Production should almost always be public.

---

## Terms Used

**Alias**: A mapping in Vercel's routing layer from a hostname (your domain) to a specific deployment artifact. Creating, updating, and deleting aliases are the fundamental operations behind domains, promotion, and rollback.

**Apex domain**: A domain at the root of a zone — `example.com` without any subdomain prefix. Requires an A record (or ANAME/ALIAS at supporting registrars) because DNS forbids CNAMEs at zone apexes.

**Anycast IP**: A single IP address announced from multiple geographic locations. Routers direct each packet to the nearest announcing node. Vercel uses anycast for its apex A records so that DNS-resolved IPs automatically route users to the nearest edge.

**Auto-assignment**: The behavior where a successful production-branch deployment is automatically promoted to production (i.e., the production alias is updated). Disabled after an instant rollback, re-enabled by promotion or "Undo Rollback."

**Instant Rollback**: A Vercel feature that reassigns the production domain alias to a previously-live deployment without triggering a rebuild. Instantaneous at the routing layer; does not revert external state or environment variable values.

**Pinned state**: The condition a project enters after an instant rollback. Auto-assignment is off; new production-branch builds will not go live until you explicitly promote a deployment.

**Promote**: The act of assigning the production alias to a specific deployment. Can be done via the dashboard, CLI (`vercel promote`), or automatically by Git-triggered builds. Synonymous with "making a deployment live."

**Deployment Protection**: The suite of access control mechanisms Vercel applies to deployment URLs. Distinct from your application's own authentication — Deployment Protection is at the infrastructure layer, before your app code runs.

**Vercel Authentication**: A Deployment Protection method that gates access to team members logged into Vercel. Available on all plans; the recommended default for preview protection.

**Password Protection**: A Deployment Protection method requiring a shared password. Available on Enterprise or as an add-on; simpler than IdP-based auth but less granular.

**Trusted IPs**: An Enterprise-only Deployment Protection method that allowlists specific IPv4 addresses and CIDR ranges.

**Passport**: A Deployment Protection method that delegates authentication to an OpenID Connect provider (Okta, Auth0, etc.).

**Protection Bypass for Automation**: A per-project token that allows automated systems (CI, monitoring, test runners) to access protected deployments without triggering authentication. Must be treated as a secret.

**Shareable Link**: A signed URL for a specific preview deployment or branch that grants view access to external parties without requiring a Vercel account.

**CNAME record**: A DNS record type that aliases one hostname to another. Used for subdomain-to-Vercel mapping. Cannot be used at the zone apex.

**A record**: A DNS record type that maps a hostname directly to an IPv4 address. Required for apex domains on Vercel.

**Nameserver (NS) delegation**: A DNS configuration where your domain's authoritative nameservers are set to Vercel's nameservers, giving Vercel full DNS management. Required for wildcard domains.

---

## Going Deeper

**Read next in this series — Lesson 9: Observability: Logs, Traces, Insights, and Drains.** You now know how to ship, revert, and gate access to deployments. The next question is: once something is live, how do you know if it is working? Lesson 9 covers Vercel's native observability surface — runtime logs, trace IDs, Web Analytics, Speed Insights — and, critically, how to pipe that telemetry into your existing observability stack via Log and Event Drains so that Vercel does not become an observability silo.

**Also worth studying:**
- **Vercel Domains documentation** (`vercel.com/docs/domains`): the canonical reference for DNS configuration, nameserver delegation, wildcard setup, and SSL certificate management.
- **Performing an Instant Rollback** (`vercel.com/docs/instant-rollback`): covers plan eligibility, the pinned state, and the exact steps for rollback and recovery.
- **Deployment Protection** (`vercel.com/docs/deployment-protection`): the full taxonomy of protection methods and bypass mechanisms, including Trusted Sources and the OPTIONS Allowlist.
- **Rolling Releases** (`vercel.com/docs/rolling-releases`): a more graduated alternative to instant promotion — gradually shifts production traffic from one deployment to another, which can reduce blast radius for risky changes.
- **The config model (Lesson 7)** is the prerequisite for understanding rollback's env var caveat. If you have not internalized the build-time versus runtime distinction, the rollback incident pattern will keep catching you.
