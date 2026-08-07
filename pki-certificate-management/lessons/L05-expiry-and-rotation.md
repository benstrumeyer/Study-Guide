# L05 — Expiry and Rotation: Why Certificates Are a Top Outage Class

## Intuition

A TLS certificate is a promise with a deadline stapled to it. Everything else in this guide — the chain of trust, the CSR flow, the handshake validation — is about whether the promise is *true*. This lesson is about the deadline: the one property of a certificate that is guaranteed to change on its own, on a schedule you set (or didn't), whether or not anyone is watching.

Here's the thing that makes expiry uniquely dangerous compared to almost every other kind of outage: it is completely predictable and completely silent until the moment it isn't. A bad deploy fails a canary. A memory leak shows up in a dashboard trending toward zero. A cert that's about to expire looks, right up until midnight, *identical* to a cert that's fine. `curl` says 200 OK. The handshake succeeds. The dashboard is green. Then one second past `notAfter`, every client in the world independently and correctly decides your service is untrustworthy, and they all decide it at the same instant, with no ramp — a step function, not a gradual degradation.

That combination — long silence, then simultaneous global failure — is why expired certificates keep taking down services that are otherwise engineered to a high standard. Ericsson's SGSN-MME software cert expired in December 2018 and cut mobile data for roughly 32 million people across O2 UK and SoftBank Japan for the better part of a day. Equifax's intrusion-detection appliance had an internal TLS-inspection certificate silently expire nearly a year before the 2017 breach, blinding the monitoring pipeline that should have caught the exfiltration in progress. Microsoft Teams went down worldwide in February 2020 because an authentication token-signing certificate expired. Spotify broke on New Year's Eve 2015 over the same root cause. None of these were sophisticated attacks. All of them were calendar problems that nobody was watching.

The mental model to hold onto for this lesson: **expiry is not a security event, it's an operations event, and it needs the same discipline you'd apply to disk space or database connection pools** — inventory what exists, monitor it continuously, alert before it's critical, and have a rehearsed response when the alert fires anyway.

## What's actually happening

Every X.509 certificate carries a `notBefore` and `notAfter` field (covered in L01). Any TLS client doing a proper handshake (L04) checks the current time against that window as a hard, non-negotiable validation step — there is no "mostly valid" state. This is a deliberate design choice, not an accident: bounding validity limits the blast radius of a compromised key, forces periodic re-verification of domain/organization control, and (as of recent years) is being pushed shorter specifically to shrink the window an attacker can exploit a stolen key before the cert ages out on its own.

**Why lifetimes keep shrinking.** For most of the Web PKI's history, certs could run 3-5 years. The CA/Browser Forum — the industry body that sets baseline requirements for publicly trusted certs — has ratcheted that down repeatedly:

| Era | Max public cert lifetime | Driver |
|---|---|---|
| Pre-2015 | Up to 60 months | No real ceiling; CAs competed on convenience |
| 2015-2018 | 39 months | First CA/B Forum ceiling |
| 2018-2020 | 825 days (~27 months) | Google/Chrome pressure |
| 2020-present | 398 days (~13 months) | Apple unilaterally enforced it in Safari; other browsers followed to avoid breakage |
| Let's Encrypt / ACME-issued | 90 days (some issuers now offer 6-day) | Automation makes short lifetimes free; short-lived certs reduce revocation reliance (see L06) |
| Industry trajectory (CA/B Forum ballot SC-081, passed 2025) | Phased reduction toward roughly 47 days by the end of the decade | Same logic taken to its conclusion: if renewal is fully automated, validity can approach "just long enough to survive an outage of the issuance pipeline" |

The pattern matters more than the exact numbers: **every reduction assumes renewal is automated.** A 47-day certificate is only survivable if a human never has to remember to rotate it. This is the industry admitting, in policy form, that manual renewal doesn't scale and doesn't stay reliable — so the lifetime is being shortened specifically to force automation into existence and to punish anyone still doing it by hand. If your organization is still manually renewing certs on annual reminders, you are on a collision course with an ecosystem that is actively removing the slack you're relying on.

**The renewal-timing problem.** There are two ways to get this wrong, and they pull in opposite directions:

- **Too late** = downtime risk. You renew close to expiry, something goes sideways (CA outage, DNS misconfiguration, a challenge that fails, a human on vacation), and now you're racing the clock with no margin. This is how most cert outages actually happen — not "nobody knew," but "we knew and planned to handle it with less runway than we needed."
- **Too early** = wasted validity and operational churn. If you renew a 90-day cert every 10 days "to be safe," you've multiplied your exposure to renewal-pipeline failures (more chances for the CA, DNS, or ACME client to hiccup) without buying any real safety margin, and you've made your CA rate limits and audit logs noisier for no benefit. For CAs that charge per-issuance, it's also just wasted money.

The industry answer is a **fixed fraction of the validity window**, not a fixed number of days. certbot and most ACME clients trigger renewal when roughly one-third of the certificate's lifetime remains — for a 90-day Let's Encrypt cert, that's around day 60 (30 days of runway). This scales correctly regardless of lifetime: a 398-day cert gets ~130 days of runway, a 90-day cert gets ~30, a hypothetical 47-day cert gets ~16. The remaining time isn't "wasted," it's the buffer that absorbs a failed renewal attempt, a CA rate-limit block, or a DNS propagation delay without threatening production.

**Expiry monitoring is a first-class SRE concern**, not a compliance checkbox, because it's the last line of defense when the renewal automation itself fails — and it *will* fail sometimes, silently, in ways that look fine until the deadline. You need to know the exact expiry date of every certificate that matters, independent of whatever renewal system claims to be handling it, and you need graduated alerts that escalate as the deadline closes in. Trusting the renewal automation to also be the only signal that renewal happened is a single point of failure disguised as a solution.

## The workflow

Building this discipline is a repeatable sequence, not a one-time project:

1. **Inventory every certificate that matters.** You cannot monitor what you don't know exists. This means public-facing TLS certs (the obvious ones), but also: internal service-to-service certs, mTLS client certs in a service mesh, certs baked into network appliances and load balancers, certs on IoT/edge devices, code-signing certs, and certs embedded in third-party SaaS integrations you configured once and forgot. Equifax's incident is the canonical example of an *internal, non-public* cert causing catastrophic downstream failure. Tag each with an owner, a criticality tier, and its expiry date.

2. **Pick a renewal trigger point matched to the cert's lifetime**, not a single organization-wide rule. Short-lived, automatable certs (ACME/90-day and shorter) renew at ~1/3 lifetime remaining, fully automated, no human in the loop for the happy path. Long-lived certs that still require manual CSR/vetting (some internal CAs, some EV certs, hardware appliance certs that need a maintenance window to install) need a calendar-based trigger — e.g., 45-60 days out — with an explicit human task, not a hope.

3. **Set graduated alert thresholds.** The de facto industry pattern is **30 / 14 / 3 days out**, each with rising severity and a different response expectation:
   - 30 days: informational, goes to the owning team's normal channel, no page. This is "you have time, start the renewal if it hasn't auto-triggered."
   - 14 days: warning, requires acknowledgment. If the automated renewal hasn't succeeded by this point, something is already wrong and needs investigation, not just waiting.
   - 3 days: page. This is a live incident-in-waiting. On-call gets paged regardless of business hours, because a cert that's 3 days from expiry with no successful renewal is a near-certain outage.

4. **Automate renewal, but monitor the automation, not just the outcome.** A renewal job can fail (bad exit code) or succeed-but-do-nothing (silent no-op) or succeed-and-deploy-the-wrong-thing. Alert on the *job's* health (last successful run, exit code, duration) as a separate signal from the *cert's* expiry countdown. If you only watch the countdown, a renewal job that's been silently failing for 45 days looks identical to one that's healthy and just hasn't run yet — until day 3, when it's too late to fix calmly.

5. **Test the full renewal path periodically, not just issuance.** Getting a new cert from the CA is the easy 20%. The failure modes cluster in the other 80%: deploying the new cert to every node that needs it, reloading the service without dropping connections, confirming the new chain still validates for every client (old intermediates cached, SNI misconfigured, wrong SAN). Run a renewal drill against a staging environment on a schedule, the same way you'd run a disaster-recovery drill.

6. **Always have a rollback path.** Never let a renewal process delete or disable the old, still-valid certificate until the new one is confirmed working in production. This single habit prevents renewal *itself* from becoming the outage — a self-inflicted version of the exact failure you're trying to prevent.

7. **Assign a named owner per certificate or certificate class.** "Someone will notice" is not an owner. Every cert in the inventory needs a team or individual whose pager it lands on, and that assignment needs to survive personnel turnover — which means it lives in the inventory system, not in one engineer's head.

8. **Run a blameless postmortem on every expiry-caused incident**, and track the corrective action to completion, not just to a ticket. The postmortems in this space have a repeating shape (see Pitfalls below); if you're not learning the shape, you'll re-live it.

## Produce the artifact

Below is a renewal runbook and expiry-monitoring plan for a hypothetical service: `checkout-api`, a public-facing payment API fronted by an NGINX ingress on Kubernetes, certificate issued via Let's Encrypt through `cert-manager`, 90-day lifetime.

**Service:** `checkout-api.example.com` — public TLS termination at the ingress, PCI-adjacent, tier-1 criticality (revenue-blocking if down).

**Certificate details:**
- Issuer: Let's Encrypt (ACME, HTTP-01 challenge via ingress)
- Lifetime: 90 days
- Managed by: `cert-manager` v1.x, `Certificate` resource in the `checkout` namespace

**Renewal trigger point:**

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: checkout-api-tls
  namespace: checkout
spec:
  secretName: checkout-api-tls
  dnsNames:
    - checkout-api.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  duration: 2160h      # 90 days
  renewBefore: 720h    # renew with 30 days remaining (~1/3 lifetime)
```

`renewBefore: 720h` means cert-manager attempts renewal automatically at day 60, giving a 30-day runway before hard expiry — enough to absorb a failed ACME challenge, a rate limit, or a DNS blip and still retry well ahead of the deadline.

**Alert thresholds (30 / 14 / 3 days):**

Monitored independently of cert-manager's internal state, via a blackbox probe against the live endpoint — because the whole point is to have a signal that doesn't trust the renewal system to be honest about its own health.

```yaml
# Prometheus blackbox_exporter probes checkout-api.example.com:443
# metric: probe_ssl_earliest_cert_expiry (unix timestamp)

groups:
  - name: cert-expiry-checkout-api
    rules:
      - alert: CertExpiry30Days
        expr: (probe_ssl_earliest_cert_expiry{instance="checkout-api.example.com:443"} - time()) / 86400 < 30
        labels:
          severity: info
        annotations:
          summary: "checkout-api TLS cert expires in <30 days"
          channel: "#checkout-eng"

      - alert: CertExpiry14Days
        expr: (probe_ssl_earliest_cert_expiry{instance="checkout-api.example.com:443"} - time()) / 86400 < 14
        labels:
          severity: warning
        annotations:
          summary: "checkout-api TLS cert expires in <14 days — verify auto-renewal succeeded"
          channel: "#checkout-eng"
          action: "Check `kubectl describe certificate checkout-api-tls -n checkout` for Ready=True"

      - alert: CertExpiry3Days
        expr: (probe_ssl_earliest_cert_expiry{instance="checkout-api.example.com:443"} - time()) / 86400 < 3
        labels:
          severity: critical
        annotations:
          summary: "checkout-api TLS cert expires in <3 days — active incident"
          page: "checkout-oncall"
```

- **30 days:** Posted to `#checkout-eng`, no action required if `cert-manager` shows `Ready=True` with a fresh renewal timestamp. Informational.
- **14 days:** Requires an on-call engineer to explicitly acknowledge and confirm the `Certificate` object's status. If renewal hasn't fired yet, escalate to manual investigation of the ACME issuer (rate limits, HTTP-01 challenge routing, DNS).
- **3 days:** Pages `checkout-oncall`. Treated as an active incident with an incident channel opened, regardless of whether a fix is already known — the point is to force human eyes on it immediately, not to wait and see.

**Owner:** Platform team owns the `cert-manager` infrastructure and `ClusterIssuer`; `checkout` team owns the `Certificate` resource and is the paged owner for the 3-day alert (they know the traffic patterns and can judge blast radius of a maintenance window if manual intervention is needed).

**Rollback plan if renewal fails:**

1. The existing Kubernetes `Secret` (`checkout-api-tls`) holding the current valid cert is **never deleted or overwritten until cert-manager confirms the new cert is issued and the `Certificate` resource is `Ready=True`.** cert-manager's default behavior already does this — the runbook's job is to make sure nobody "helps" by manually clearing it during a panic.
2. If automated renewal is failing repeatedly (visible at the 14-day alert), the on-call engineer manually triggers issuance via a backup path: a pre-staged CSR against a secondary ACME account (separate rate-limit bucket) or, if ACME itself is degraded, a manually-obtained cert from the paid CA already under contract for exactly this scenario.
3. If the 3-day threshold is hit with no successful renewal, declare an incident. Options in priority order: (a) force a manual ACME retry with verbose logging to diagnose the challenge failure, (b) fail over to the backup CA path from step 2, (c) as a last resort, extend a maintenance window and communicate a possible brief service interruption at the expiry boundary rather than let it happen silently.
4. Post-incident: even if the 3-day page resolves cleanly, it triggers a mandatory postmortem — reaching 3 days out with no renewal is itself the failure, independent of whether an outage actually occurred.

## Pitfalls

- **Monitoring the cert but not the renewal job.** A green "days until expiry" dashboard tells you nothing about whether the automation that's supposed to reset that countdown is actually working. Alert on renewal job success/failure as its own signal.
- **The forgotten internal service.** Public-facing certs get attention because customers notice when they break. Internal admin panels, monitoring dashboards, service-mesh mTLS leaves, and network appliance certs (the Equifax failure mode) don't have an angry customer to force discovery — they need to be in the inventory *because* nobody will complain until something downstream silently breaks.
- **Stale automation that "worked last time."** A renewal script that depends on a DNS provider's API, an old ACME account key, or a hardcoded challenge path is fragile to any upstream change. DNS providers get migrated, API tokens rotate or expire, IAM policies tighten — and the renewal script fails the *next* time it runs, which might be months after the last person who touched it moved teams.
- **Silent renewal failures.** The worst version of this: the renewal job fails, logs an error nobody reads, and the system has no independent expiry check to catch it. The fix is structural — never let the only monitoring signal be internal to the same system that's supposed to do the renewing.
- **No rollback plan, so renewal itself becomes the outage.** Deploying a freshly renewed cert that has a chain problem, wrong SAN, or a broken intermediate can take down a service that was previously fine. Always keep the old cert valid and serving until the new one is verified end-to-end.
- **Alerting fatigue from too-early thresholds.** If every cert fires a 30-day "warning" that nobody ever needs to act on, teams start ignoring the channel, and the signal is dead by the time the 3-day page matters. Match severity to actual required action, not just to elapsed time.
- **No named owner.** Certs issued by a departed engineer, or provisioned as part of a one-off project, drift into an ownerless state. When they expire, the incident response starts with "whose service is this," which burns the exact runway the alert thresholds were designed to preserve.
- **Treating cert expiry as a security incident instead of an ops incident.** This mismatch sends the wrong responders and wastes the golden hour. It's an availability problem first; open the standard ops/SRE incident process, not a security investigation, unless evidence of compromise actually appears.
- **Assuming shorter industry-mandated lifetimes are "someone else's problem."** As public CA lifetimes keep shrinking (L06), any team still doing manual renewal on annual reminders is going to hit a wall — the runway keeps shrinking whether or not the process matures to match it.

## Terms used

- **notBefore / notAfter** — the X.509 fields defining a certificate's validity window; the hard boundary every TLS client checks during handshake validation.
- **Renewal trigger point** — the moment (calendar date or fraction of remaining lifetime) at which a renewal process is initiated, chosen to leave enough runway to absorb a failed attempt.
- **renewBefore** — a cert-manager field specifying how much time before expiry to attempt renewal; the Kubernetes-native expression of the renewal trigger point.
- **Alert threshold** — a countdown checkpoint (e.g., 30/14/3 days) that triggers a graduated response as expiry approaches.
- **Cert inventory** — the authoritative, continuously maintained list of every certificate in an organization, tagged with owner, expiry, and criticality; the precondition for any monitoring to be complete.
- **Cert sprawl** — the uncontrolled proliferation of certificates across services, appliances, and integrations without central tracking, the root condition that produces "forgotten" certs.
- **Silent renewal failure** — a renewal automation failing without producing an alert distinguishable from normal operation, discovered only when the underlying cert actually expires.
- **Blackbox probe** — an external monitoring check (e.g., Prometheus `blackbox_exporter`) that inspects a live endpoint's presented certificate independent of whatever internal system claims to manage it.
- **probe_ssl_earliest_cert_expiry** — the blackbox_exporter metric exposing the expiry timestamp of the nearest-to-expiring cert in a chain, the standard building block for expiry alerting.
- **Rollback plan** — the predefined procedure to preserve service availability if a renewal attempt fails or deploys a broken certificate, centered on never removing a valid old cert prematurely.
- **Blameless postmortem** — an incident review focused on systemic and process causes rather than individual blame, used here to extract the recurring "forgotten service / stale automation / silent failure" pattern.

## Going deeper

- **[[./L06-revocation-crl-ocsp-stapling.md]]** — the flip side of lifetime: why shrinking validity windows are partly a *substitute* for reliable revocation, and how short-lived certs change the incident-response calculus.
- **[[./L07-acme-and-automation.md]]** — the deep dive on the ACME protocol and auto-renewal pipelines referenced here (cert-manager, certbot, challenge types); this lesson assumed the mechanics, L07 explains them.
- **[[./L04-tls-handshake-validation.md]]** — why validity-window checking is a non-negotiable step in every handshake, not a policy layered on top.
- **[[./L09-private-ca-hsms.md]]** — internal/private CA renewal has different constraints (no ACME rate limits, but often more manual CSR/vetting steps) that change how the renewal-timing tradeoff plays out.
- **[[./L10-build-vs-buy-incident-response.md]]** — the architect-level view: how expiry monitoring rolls up into org-wide incident response and key-compromise planning.
- **../incident-response/_index.md** — general incident response and blameless postmortem practice that this lesson's postmortem pattern draws on directly.
- **../kubernetes/_index.md** — for teams running `cert-manager` as in the worked artifact, the Kubernetes-specific operational concerns (RBAC on `Secret` objects, namespace isolation) that surround this workflow.
- **../supply-chain-security/_index.md** — renewal automation is itself a dependency chain (ACME client, DNS API, CA infrastructure); the "stale automation" pitfall is a supply-chain-security problem wearing a PKI hat.
