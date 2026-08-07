# PKI & Certificate Management: Tools

> The staff engineer's instrument panel for X.509 — the handful of tools that turn "the padlock is broken" into "the intermediate isn't being served, here's the exact line to fix."

Certificates fail in a small number of characteristic ways (see [debug.md](./debug.md)), and almost every one of them is diagnosable from the command line in under a minute *if* you know which instrument answers which question. The trap is that browsers and load balancers hide the actual bytes behind a friendly padlock or a generic "your connection is not private," so the first job of every tool below is to strip away the abstraction and show you the raw chain, the raw validity window, the raw validation verdict. This guide assumes the vocabulary from [concepts.md](./concepts.md) — chain of trust, SAN, `notAfter`, stapling, ACME challenge. If a term is unfamiliar, read the ladder first; here we're concerned with *seeing* those things, not defining them.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `openssl s_client` | "What chain is this server *actually* presenting on the wire, right now, for this SNI hostname?" | First move for any live TLS problem — it shows you ground truth, not what the config claims |
| `openssl x509` | "What's inside this one certificate — dates, SANs, issuer, key usage?" | Once you have a cert in hand and need to read its fields |
| `openssl verify` | "Does this chain actually build to a trusted root, and if not, at which link does it break?" | When the handshake fails validation and you need to localize the broken link |
| `openssl ocsp` / `-status` | "Is this cert revoked, and is the server stapling a fresh OCSP response?" | Revocation problems, stapling misconfig, hard-fail clients |
| Certificate Transparency logs (crt.sh) | "Every cert ever issued for this domain, by anyone — including ones I didn't authorize" | Inventory discovery, shadow-cert hunting, mis-issuance detection |
| ACME client state (certbot / cert-manager) | "Did automated renewal actually succeed, and if not, which challenge failed?" | Any renewal that didn't happen or a cert that didn't rotate |
| Blackbox expiry monitoring | "How many days until *every* cert I care about expires — measured externally?" | Continuous, before the incident — this is the smoke detector |
| Trust-store inspection (`update-ca-certificates`, `keytool`, Keychain) | "Does *this specific client* trust the root that signed the cert?" | "Works in my browser, fails in the Java service / the old device" |

## Core tools, deeply

### `openssl s_client` — the ground-truth probe

**What it is:** a raw TLS client that connects to a server, performs the handshake, and dumps everything it saw — the presented chain, the negotiated protocol and cipher, and whether verification succeeded. It is the single most important tool in this domain because it shows you *what the server is serving*, which is frequently not what anyone believes it is serving.

**How a staff engineer actually uses it:** not to "test if TLS works" — the browser already told you it doesn't. You use it to answer a sharper question the browser refuses to: *what exactly is on the wire?* The invocation that matters is a connection that pins the SNI hostname explicitly (`-servername`) and dumps the full chain (`-showcerts`), because the number-one production cert bug — the one that hits half of all "but it works locally" reports — is a server that serves the leaf certificate but forgets to serve the intermediate. Browsers paper over this by using cached or AIA-fetched intermediates, so the site looks fine to you and broken to a stricter client (a Go service, an older Android device, a payment gateway). `s_client -showcerts` shows you the chain the server *actually sent* — if you see one certificate where there should be two or three, you've found the bug in ten seconds, and no amount of staring at the browser would have revealed it.

The second habit: pipe its output straight into `openssl x509` to read the dates and SANs of whatever was served, rather than reading a file on disk. The file on disk is what you *think* is deployed; `s_client | x509` is what's *actually* deployed, after every load balancer, sidecar, and CDN in the path has had its say. Those two disagree more often than anyone likes.

**One power move:** connect with `-servername` set to the hostname the failing client uses, then again with a *different* hostname (or none). If you get different certificates back, you've caught an SNI routing bug — the server is selecting the wrong cert based on the handshake's SNI extension, which is invisible to any tool that doesn't let you control SNI independently of the TCP destination. This is how you catch "the CDN is serving the default cert to clients that don't send SNI."

**Blind spot:** `s_client` tells you what the server sends, but it verifies against *your* machine's trust store, not the failing client's. A green "Verify return code: 0 (ok)" on your laptop means nothing about whether the embedded device or the corporate-proxied browser will trust it. It also can't tell you *why* a well-formed chain is being rejected by a policy you don't share — CT requirements, name constraints, a distrusted CA. It shows you the bytes; it can't show you someone else's opinion of those bytes.

### `openssl x509` — the certificate reader

**What it is:** the decoder for a single certificate. It turns the opaque base64 PEM blob into human-readable fields: subject, issuer, `notBefore`/`notAfter`, the Subject Alternative Name list, key usage and extended key usage, the signature algorithm, the serial number.

**How a staff engineer actually uses it:** you rarely want the full `-text` dump — it's a wall of hex. You want *targeted* reads: just the dates when you're chasing expiry, just the SANs when you're chasing a hostname-mismatch, just subject-and-issuer when you're tracing a chain by hand. The discipline is to ask one question per invocation, because the field you need is usually buried three screens deep in the full dump and you'll skim past it. When you're debugging a hostname mismatch, the SAN list is the only thing that matters — the legacy Common Name field has been ignored by browsers for years, so a cert can have the "right" CN and still be rejected because the hostname isn't in the SAN. Reading the SAN directly settles the question that the error message ("name mismatch") only gestures at.

**One power move:** chain it to `s_client` so you never touch a file — read the dates and SANs of the cert a live server is *actually* serving in one pipe. This collapses the gap between "the cert file in the repo" and "the cert on the socket," which is exactly where deploy bugs hide.

**Blind spot:** `x509` reads *one* certificate in isolation. It will happily tell you a leaf is "valid" (dates fine, SANs fine) while the chain above it is broken, the issuer is untrusted, or the cert has been revoked. A certificate that parses cleanly is not a certificate that validates. For the chain verdict you need `verify`; for revocation you need `ocsp`.

### `openssl verify` — the chain adjudicator

**What it is:** the tool that runs the actual path-building and path-validation algorithm — does this leaf chain up, signature by signature, to a root in the trust store you point it at? — and, crucially, tells you *where* it breaks when it breaks.

**How a staff engineer actually uses it:** the value here is the *error string*, not the pass/fail. "unable to get local issuer certificate" means the chain is incomplete — an intermediate is missing (the server didn't send it, or your CAfile doesn't have it). "self-signed certificate in certificate chain" means the chain terminates at a root your store doesn't trust. "certificate has expired" localizes to a specific cert in the path, not necessarily the leaf — a common shock is an *intermediate* that expired while the leaf is still fine. You feed `verify` an explicit CAfile representing a specific client's trust assumptions, which lets you reproduce "trusted here, rejected there" deterministically: build the CAfile the way the failing client sees the world, and watch `verify` reject the same cert your browser accepts.

**One power move:** to reproduce a strict client's rejection, run `verify` against a CAfile that contains *only* the roots that client trusts, omitting whatever your OS added. If it fails where the browser succeeded, you've proven the problem is trust-store scope, not the certificate — and you've turned an un-reproducible "only fails on their machine" into a local, deterministic failure you can iterate against.

**Blind spot:** `verify` checks structure and trust and dates. It does *not*, by default, check revocation (that's `ocsp`/CRL), and it does not enforce every policy a real client enforces — Certificate Transparency presence, CAA, HSTS, name constraints, or an OS-level distrust of a specific CA. A chain that `verify` blesses can still be rejected by Chrome for reasons `verify` never looks at.

### `openssl ocsp` and `s_client -status` — the revocation and stapling probes

**What they are:** `openssl ocsp` queries an OCSP responder to ask "is this specific serial number revoked?"; `s_client -status` asks the *server* to include its stapled OCSP response in the handshake so you can see what it's actually presenting.

**How a staff engineer actually uses them:** revocation is the murkiest corner of PKI, and the two failure shapes are opposite. First: a cert *is* revoked but clients aren't noticing (soft-fail is the browser default — most browsers treat an unreachable OCSP responder as "probably fine" and let the connection through), so you use `openssl ocsp` to get the authoritative answer the browser is quietly ignoring. Second, and far more common in production: stapling is *broken*, and hard-fail clients are being rejected. You check `s_client -status` to see whether the server is stapling a response at all, and whether the stapled response is fresh or stale — a server stapling an OCSP response that expired last week will get hard-fail clients rejected even though the certificate itself is perfectly valid. That's a brutal bug because the cert looks fine to every tool that only reads the cert.

**One power move:** when a fraction of clients intermittently fail a handshake that succeeds for everyone else, check the *freshness* of the stapled response, not the cert. A stapling job that silently stopped refreshing produces exactly this symptom — mostly-works, occasionally-fails — and it points nobody at the cert, because the cert is innocent.

**Blind spot:** OCSP tells you about revocation *at the moment you ask*, and responders lie by omission when they're down (you get an error, not a "no"). Neither tool tells you what *policy* a given client applies to a revoked-or-unknown answer — whether it soft-fails, hard-fails, or (like most modern browsers) relies on a pushed revocation set (CRLSets/OneCRL) instead of live OCSP entirely, which means your `openssl ocsp` result may not reflect what the browser actually does.

### Certificate Transparency logs — the inventory you didn't build

**What they are:** public, append-only logs into which every publicly-trusted CA is required to record every certificate it issues. crt.sh and similar front-ends let you search them by domain.

**How a staff engineer actually uses them:** this is the antidote to *cert sprawl* (the [expiry lesson](./lessons/L05-expiry-and-rotation.md)'s central villain). Your internal inventory is only as good as your discipline; CT logs are an *external, authoritative* record of every cert anyone convinced a public CA to issue for your domains. You query them for two reasons. Inventory: find the certs your teams provisioned and forgot — the ones that will expire with no owner and no alert. Security: find certs you *didn't* authorize — a cert issued for your domain by a CA you don't use is either a rogue shadow-IT deployment or an active mis-issuance/attack, and CT is the only place that signal exists before the cert is used against you.

**One power move:** set up CT-log *monitoring* (a saved search or a monitoring service) so you're notified when a new cert is issued for your domains — turning CT from a thing you check during an incident into a tripwire that fires the moment an unauthorized or forgotten cert appears.

**Blind spot:** CT only covers *publicly-trusted* certs. Your private-CA certs (the [private-CA lesson](./lessons/L09-private-ca-hsms.md)), your internal mTLS mesh, your self-signed dev certs — none of them appear in CT, because no public CA logged them. For that half of your estate, CT is blind and you're back to needing a real internal inventory.

### ACME client state — certbot and cert-manager

**What they are:** the automation that issues and renews certs unattended (the [ACME lesson](./lessons/L07-acme-and-automation.md)). certbot on a host, cert-manager in Kubernetes. Both keep queryable state about what they've issued and what they're trying to renew.

**How a staff engineer actually uses them:** the golden rule from the expiry lesson is *monitor the automation, not just the outcome* — and these tools are how you interrogate the automation. certbot can list what it manages and, critically, do a dry-run renewal that exercises the full challenge path against staging without burning rate limits or touching production — you run that on a schedule, not once, because the renewal that matters is the *next* one and the DNS API token or challenge route that worked last quarter may have quietly rotted. In cert-manager, you don't stare at the `Certificate` object's happy `Ready` condition; you walk *down* the object graph it spawns — `Certificate` to `CertificateRequest` to `Order` to `Challenge` — because a stuck renewal parks a failing `Challenge` resource with the real error (HTTP-01 route returning the wrong body, DNS-01 record not propagating) that the top-level object summarizes away.

**One power move:** when a cert-manager renewal is "stuck," go straight to the `Challenge` resource's events. Ninety percent of stuck ACME renewals are a challenge that can't be satisfied — an ingress not routing `/.well-known/acme-challenge/`, a DNS provider credential that expired, a CAA record blocking the issuer — and the `Challenge` object names the exact failure while everything above it just says "not ready."

**Blind spot:** the ACME client knows what *it* did. It does not know whether the renewed cert actually got *deployed and served* — cert-manager can cheerfully report `Ready=True` for a secret that a misconfigured ingress isn't mounting, or that a pod cached at startup and never reloaded. The client's success is necessary, not sufficient; the wire is the only source of truth, which loops you back to `s_client`.

### Blackbox expiry monitoring — the smoke detector

**What it is:** external probing that connects to your endpoints and exports the expiry timestamp of the presented cert as a metric — Prometheus `blackbox_exporter`'s `probe_ssl_earliest_cert_expiry` is the canonical building block — feeding graduated alerts.

**How a staff engineer actually uses it:** the entire point is *independence*. It probes the live endpoint from outside and reports what's actually being served, so it catches the failure the renewal automation can't self-report: the silently-failing renewal job. If your only expiry signal comes from the same system that does the renewing, a renewal that's been broken for six weeks looks identical to one that's healthy and hasn't fired yet — right up until expiry. Blackbox monitoring is the second, independent signal that breaks that single point of failure. Staff move: wire it to graduated thresholds (the 30/14/3-day pattern from the expiry lesson) with severity matched to *required action*, not just elapsed time, so the 3-day page still means something when it fires.

**One power move:** probe from a vantage point that resembles your *clients*, not your infrastructure — external to your network, without your internal trust store — so the probe fails for the same reasons a real user's client would, catching intermediate-not-served and trust-scope bugs that an internally-run probe (which trusts your private roots and has your intermediates cached) would sail right past.

**Blind spot:** it monitors the endpoints you *told* it about. Every forgotten internal service, every appliance cert, every cert not on the probe list is invisible — which is why blackbox monitoring and CT-log/inventory discovery are complements, not substitutes: one watches the certs you know about, the other finds the ones you don't.

### Trust-store inspection — the "who trusts what" tools

**What they are:** the per-platform commands that show you what a *specific runtime* trusts — the system bundle managed by `update-ca-certificates` on Linux, `keytool -list` against a Java `cacerts` keystore, the macOS Keychain, and the analogous stores browsers and language runtimes ship.

**How a staff engineer actually uses them:** the moment a bug is "works in my browser, fails in the Java service" (or the old Android device, or the corporate-proxied laptop), the certificate is almost never the problem — the *divergent trust store* is. Java infamously ships its own `cacerts` that doesn't track the OS store, so a root the OS trusts can be entirely absent from the JVM's view, and a service will reject a cert every browser accepts. You inspect the *failing* runtime's store directly, confirm the root or intermediate is missing (or that a corporate MITM proxy's root needs to be *added*), and you've localized the fault to trust configuration rather than burning hours re-issuing a cert that was fine all along.

**One power move:** when only one client type fails, diff its trust store against a working client's *before* touching the certificate. The cert is shared across all of them; the trust store is what differs, so that's where the bug is — and re-issuing the cert can't fix a missing-root problem.

**Blind spot:** these tools show you the store's *contents*, not the runtime's *policy*. A root can be present and still distrusted by an override (a browser's specific-CA distrust, an expiration-based or name-constraint policy). Presence in the store is necessary but not always sufficient, and it says nothing about revocation, CT enforcement, or pinning layered on top.

## Choosing under pressure

Match the tool to the symptom on the very first move — the wrong first instrument costs you the golden ten minutes.

- **"Site down, browser says cert error, customers screaming."** First: `s_client -showcerts` against the live endpoint with the right SNI. In one shot it tells you whether the chain is complete, whether the dates are valid, and whether *your* machine trusts it. That single output routes you: missing intermediate to config/deploy fix; expired to renewal path; name mismatch to SAN/routing. Do not open a dashboard first — go to the wire.

- **"Renewal was supposed to happen and didn't; cert still shows the old expiry."** First: interrogate the ACME client's state, not the cert. certbot dry-run, or cert-manager's object graph down to the `Challenge`. The cert is a *symptom*; the failed challenge is the cause, and it names itself.

- **"Works for most clients, fails for some / intermittently."** First: suspect trust-store divergence or stale stapling, not the cert. Inspect the *failing* client's trust store, and check `s_client -status` for a stale OCSP staple. The cert validates for the majority precisely because the cert is fine — the difference lives in the client or the staple.

- **"We think there might be a rogue or forgotten cert for our domain."** First: CT logs (crt.sh). It's the only external, authoritative record of what public CAs issued for you. Then cross-reference against your inventory to separate "forgotten but ours" from "we never authorized this."

## Setup that pays rent

The staff move is temporal: the incident is not the time to add logging. Every instrument above is far more valuable installed *before* the outage than reached for *during* it. Configure these while it's calm:

- **External blackbox expiry monitoring on every cert that matters, with graduated 30/14/3-day alerts** — this is the single highest-leverage investment in the domain. It converts expiry from a silent step-function outage into a paged warning with days of runway. It must be *external* and *independent* of your renewal automation, or it's just the renewal system grading its own homework.

- **CT-log monitoring for your domains** — a standing tripwire that fires when any cert is issued for you, turning shadow certs and mis-issuance from an incident-time discovery into a same-day alert. Pair it with an internal inventory (owner, criticality, expiry per cert) so blackbox monitoring knows what to probe and CT results have something to reconcile against. Between them: certs you know about are watched, certs you don't are surfaced.

- **Alerting on the renewal *automation's* health as a separate signal from cert expiry** — last-successful-run, exit code, challenge-success for certbot/cert-manager. This is the difference between catching a broken renewal at day 45 and discovering it at day 3.

- **A scheduled renewal dry-run against staging** — the renewal path (challenge routing, DNS API creds, deploy-and-reload) rots silently between renewals. Exercise it on a cadence so the failure surfaces on a Tuesday afternoon, not at 2 a.m. when the real cert is expiring.

- **A documented, rehearsed manual-issuance fallback** — a backup CA already under contract, a secondary ACME account in a separate rate-limit bucket, and the exact runbook to use them. When automated issuance is the thing that's broken, you don't want to be reading a CA's signup flow for the first time under a countdown.

- **A pinned `openssl` you trust and a saved snippet library** — the one-liners for "read the live chain," "check dates on the wire," "verify against a specific CAfile," "check the staple." Muscle memory during an incident comes from having typed them a hundred times when it didn't matter.

## See also

- [concepts.md](./concepts.md) — the ten-rung ladder these tools operate on
- [debug.md](./debug.md) — the failure taxonomy and triage sequence these instruments feed
- [L01 — X.509 Anatomy and Keypairs](./lessons/L01-x509-anatomy-and-keypairs.md) — what the fields `x509` decodes actually mean
- [L06 — Revocation: CRL, OCSP, Stapling](./lessons/L06-revocation-crl-ocsp-stapling.md) — the model behind the OCSP/stapling probes
- [L07 — ACME and Automation](./lessons/L07-acme-and-automation.md) — the automation whose state you interrogate
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — the monitoring and alerting discipline the expiry smoke-detector is one instance of
- [../secrets-management/_index.md](../secrets-management/_index.md) — private keys and ACME credentials are secrets; how they're stored gates what these tools can even do
