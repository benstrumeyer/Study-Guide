# PKI & Certificate Management: Debugging at Staff Level

> How certificate systems actually fail in production, the order you look at things, and when a staff engineer stops root-causing a TLS outage and starts stabilizing it instead.

Certificate bugs have a personality unlike most production failures, and understanding that personality is half the battle. They are *binary* — a cert validates or it doesn't, there is no "mostly valid" (the [handshake lesson](./lessons/L04-tls-handshake-validation.md) hammers this). They are frequently *synchronized* — an expiry fails every client on Earth at the same instant, with no ramp. They are often *invisible until the boundary* — everything is green, then it isn't. And they love to be *someone else's-machine-only* — trusted here, rejected there, un-reproducible until you understand trust stores. This playbook is about developing an instinct for that personality. It assumes the vocabulary of [concepts.md](./concepts.md) and the instruments of [tools.md](./tools.md); here we're concerned with *diagnosis under pressure*.

## How this layer fails

The failure modes cluster into a taxonomy. Learn the shapes and most incidents become pattern-matching instead of exploration.

- **Expiry — the silent step function.** The signature failure of this whole domain. A cert crosses `notAfter` and every client rejects it simultaneously. Predictable, preventable, and yet the most common cert outage there is (the [expiry lesson](./lessons/L05-expiry-and-rotation.md) catalogs the Ericsson, Microsoft Teams, and Equifax cases). The defining trait: zero warning from the system itself right up to the boundary, because a cert one second from expiry is byte-identical to a healthy one.

- **Incomplete chain — the "works in my browser" classic.** The server serves the leaf but not the intermediate(s). Browsers hide it (they cache intermediates or fetch them via the cert's AIA extension); stricter clients — Go services, older Android, payment gateways, anything that won't chase AIA — reject it. The symptom is maddeningly partial: fine for most humans, broken for a machine client, and no error anyone can reproduce by clicking around.

- **Trust anchor missing — the divergent-store failure.** The chain is complete and valid, but *this particular client* doesn't trust the root that signed it. Java's separate `cacerts`, an embedded device with a frozen root bundle, a corporate MITM proxy whose root the service doesn't have. The cert is innocent; the client's worldview is the bug.

- **Name mismatch — SAN, not CN.** The hostname the client used isn't in the cert's Subject Alternative Name list. Modern clients ignore the legacy Common Name entirely, so a cert with the "right-looking" CN still gets rejected. Wildcards that don't span the depth (`*.example.com` doesn't match `a.b.example.com`), or a SAN list that missed a hostname, are the usual culprits.

- **Revocation and stapling failures.** Two opposite shapes. A revoked cert that clients don't notice (soft-fail default). Or — far more common — a *valid* cert whose server staples a *stale* OCSP response, getting hard-fail clients rejected while the cert itself is fine. The stapling variant is a heisenbug because every cert-reading tool says the cert is healthy.

- **Clock skew — validity against the wrong "now."** The validity window is checked against the *client's* clock. A device with a wrong clock (dead RTC battery, unsynced NTP, a container with a skewed host) will reject a perfectly valid cert as not-yet-valid or expired, or accept an expired one. The cert is fine; time is the bug, and it's the client's time, not yours.

- **Renewal automation rot.** The ACME pipeline that worked last quarter silently fails this quarter — a rotated DNS API token, a moved challenge route, a tightened CAA record, an expired ACME account key. Because renewal is infrequent, the rot is invisible between runs and surfaces as a slow-motion march toward an expiry outage.

- **Deploy gap — renewed but not served.** The newest and most modern failure: automation *did* renew the cert (cert-manager says `Ready=True`), but the new cert never reached the socket — an ingress didn't reload, a pod cached the old cert at startup, a load balancer wasn't updated. The control plane is happy; the data plane is serving yesterday's cert.

## The triage sequence

The first fifteen minutes decide whether this is a ten-minute fix or a two-hour flail. The ordering below is not arbitrary — each step is chosen to *cut the largest branch of the search space first*.

**First: go to the wire, not the dashboard.** `openssl s_client -showcerts` against the failing endpoint with the exact SNI hostname the failing client uses. This one command collapses most of the taxonomy at once: it shows the full chain the server is *actually* serving (catches incomplete-chain), the dates on every cert in it (catches expiry — and catches an expired *intermediate*, which people miss), and your machine's verify verdict. You start here because the dashboard, the config file, and the cert in the repo all describe *intended* state; the wire is *actual* state, and cert bugs live in the gap between the two. Never debug the config before you've seen the socket.

**Second: check the clock — both ends.** If `s_client` says "expired" or "not yet valid" but the dates look wrong for that verdict, or if the failure is isolated to specific clients, verify the clock on the *client* side. This is second because it's cheap, it's a common false-lead generator, and validity is evaluated against the client's "now" — an outage that's really clock skew will send you chasing a certificate that was never the problem. Rule it out early so it can't waste the next hour.

**Third: reproduce the *specific* client's trust decision.** If the wire looks healthy from your machine but a client still fails, the divergence is trust scope, not the cert. Rebuild the failing client's worldview — `verify` against a CAfile containing only that client's roots, or inspect that runtime's actual store (the JVM `cacerts`, the device bundle). This is third because it's the step that converts an un-reproducible "only fails on their machine" into a deterministic local failure, and you can't fix what you can't reproduce. Do it before you start theorizing about the cert.

**Fourth: interrogate the automation, if renewal is in the story.** Only now, if the cert is expired-or-stale and it *should* have renewed, walk the ACME client's state — certbot's status/dry-run or cert-manager's object graph down to the `Challenge`. This is fourth because it only matters once the wire has confirmed the served cert is old; jumping here first means debugging the renewer for a cert that actually renewed fine but never got deployed.

The through-line: **each step eliminates a whole category before spending effort inside it.** Wire before config. Clock before cert. Trust-scope before re-issuance. Automation before assuming automation.

## Localizing the fault

The domain's saving grace is that the chain is a *linear structure*, which makes bisection natural. Use it.

- **Bisect the chain, link by link.** A validation failure lives at a specific link. Walk from leaf upward: is the leaf's date valid? Does the leaf's issuer field match the intermediate's subject? Is the intermediate present *on the wire* at all? Does the intermediate itself validate (its own dates, its own issuer)? Does the chain terminate at a root in the target trust store? Each question isolates one link. "unable to get local issuer certificate" points at a *missing* link (server didn't send it); "certificate has expired" points at *which* cert in the path died — and it is not always the leaf. This turns "the chain is broken" into "the second intermediate expired," which is a fix, not a mystery.

- **Bisect the client population.** Trusted-here-rejected-there is a bisection over *clients*, not certs — because the cert is constant across all of them. Diff the working client against the failing one along the axes that matter: trust store contents, whether it chases AIA to fetch missing intermediates, its clock, its revocation policy, its TLS version floor. The single axis that differs is your bug. Re-issuing the cert can't help, because the cert was never the variable.

- **Bisect served-vs-stored.** When the config claims one thing and behavior suggests another, compare the cert *on the wire* (`s_client | x509`) against the cert *on disk*. If they differ, the bug is in the deploy/serving path — a load balancer, a sidecar, a CDN, an unreloaded process — not in the certificate. This one cut instantly separates "wrong cert issued" from "right cert not deployed," two problems with completely different fixes.

- **Bisect the timeline against the cert's dates.** Pull the `notBefore`/`notAfter` of the served cert and lay them against the moment the incident started. If the failure onset matches `notAfter` to the second, it's expiry, full stop — stop investigating and go renew. If onset *precedes* any date boundary, expiry is exonerated and you look elsewhere (a deploy, a trust change, a revocation). The timestamps are a free, decisive alibi.

## The hard bugs

Every domain has its nightmares — the bugs that eat a weekend. Here are PKI's, and how a staff engineer corners each.

**The stale OCSP staple (the heisenbug).** A valid cert, a small and *intermittent* fraction of clients failing the handshake, every cert-reading tool insisting the cert is perfectly healthy. The trap is that you keep inspecting the certificate, and the certificate is innocent — the server is stapling an OCSP response that expired, and only hard-fail clients (and only when they don't have a fresh cached response of their own) reject it. **How you corner it:** stop looking at the cert and look at the *staple* — `s_client -status` and check the response's freshness, not the cert's dates. The tell is that the failure correlates with client strictness and staple age, never with anything about the certificate itself. Once you know to check the staple, it's a five-minute fix; without that instinct, it's a five-hour one.

**The expired intermediate (the misdirected expiry).** A cert outage that reads as expiry, but the *leaf* has plenty of validity left, so the team ignores expiry and chases ghosts. The cert that died is an *intermediate* up the chain — its own `notAfter` passed, invalidating everything beneath it including your still-fresh leaf. **How you corner it:** never check only the leaf's dates. Run `s_client -showcerts` and read the dates on *every* cert in the chain. The expired link announces itself the moment you stop assuming "expiry" means "the leaf." Whole fleets have gone down because one shared intermediate aged out and nobody's monitoring watched anything but leaves.

**The clock-skew phantom.** A device or container rejects a cert as expired or not-yet-valid, but the cert is demonstrably fine — it validates everywhere else. The bug is the *client's* clock: a dead RTC battery, an unsynced container, an NTP outage. It's a nightmare because the error message ("certificate expired") points confidently at the cert, and the cert is the one thing that's correct. **How you corner it:** when a validity failure is isolated to specific clients while the same cert validates elsewhere, check the failing client's system time *before* touching the cert. If its clock is wrong, you're done — the fix is NTP, not PKI. The signature is the contradiction itself: "expired" on one client, "valid" on another, same cert, same instant.

**The renewed-but-not-served deploy gap.** The most modern nightmare, and the one that catches teams who did everything right. Automation renewed the cert; cert-manager reports `Ready=True`; the monitoring that watches the *renewal system* is green — and the service is still serving the old, now-expired cert because the new one never reached the socket (ingress didn't reload, pod cached at startup, LB not updated). The control plane's success is a *lie* about the data plane. **How you corner it:** trust only the wire. When the renewer claims success but clients still fail, `s_client` the live endpoint and compare the served cert's dates to what the renewer says it issued. The gap between "issued" and "served" is the bug, and it lives in the reload/deploy path, not in PKI at all. This is exactly why the [tools guide](./tools.md) insists blackbox monitoring probe the *endpoint*, not the renewal system.

**The shadow cert nobody owns.** An outage on a hostname no current engineer recognizes, provisioned by someone who left, expiring with no owner and no alert. It's a nightmare because incident response *starts* with "whose service is this," burning the exact runway that alerting was supposed to buy. **How you corner it:** Certificate Transparency logs (crt.sh) are the external record of every public cert for your domains — they find the forgotten ones your internal inventory missed. The real cornering, though, is preventive: CT monitoring plus a real inventory so the shadow cert surfaces as an alert months before it becomes a 2 a.m. page with no owner.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them in advance saves hours.

- **"Certificate expired" that isn't the cert.** The single most misleading error string in PKI. It can mean the leaf expired (real), an *intermediate* expired (misdirected — the leaf is fine), or the *client's clock* is wrong (not a cert problem at all). The error names the cert with total confidence in all three cases. Never accept it at face value — confirm *which* cert and *whose* clock.

- **"Works in my browser."** The most expensive false comfort in the domain. Browsers are the *most forgiving* TLS clients in existence — they cache intermediates, chase AIA to fetch missing ones, soft-fail revocation, and carry a huge trust store. A cert that works in your browser can be broken for every strict machine client you have. Browser success proves almost nothing about a service-to-service failure; test with the *actual* failing client.

- **Blaming the certificate for a trust-store problem.** When one client type fails and others don't, the instinct is to re-issue the cert. But the cert is *constant* across all those clients — the variable is the trust store. Re-issuing burns an hour and changes nothing, because a missing root can't be fixed by minting a new leaf signed by that same missing root.

- **Trusting the renewal system's green checkmark.** `Ready=True` from cert-manager means the cert was *issued*, not *served*. Teams see the control-plane success and stop looking, while the data plane serves a stale cert. The green checkmark is a claim about the wrong layer.

- **Assuming a partial-failure means a flaky network.** Intermittent handshake failures get written off as "the network." Often it's a stale OCSP staple or a subset of clients with a divergent trust store — deterministic causes wearing an intermittent mask. "Flaky" is a hypothesis to disprove, not a diagnosis.

## When to stop debugging

The mark of a staff engineer in a cert outage is knowing that **root cause is not the first priority when a cert is down — restoring trust on the wire is.** Certificate failures are unusually amenable to fast mitigation, so the mitigate-first bar is *low* here, and you should clear it early.

**Rollback / mitigate first when:** the cause is (or looks like) expiry, a bad renewal that deployed a broken cert, or a chain that regressed after a deploy. In every one of these, a known-good previous cert or a freshly-issued replacement restores service *now*, and you root-cause afterward from a stable position. The expiry lesson's iron rule applies in reverse during an incident: because you (should have) never deleted the old valid cert, rolling back to it is often the fastest path back to green. If a renewal deployed a cert with a broken chain or wrong SAN, revert to the prior cert before you diagnose *why* the new one was wrong — the service being down is the emergency; the root cause is a Tuesday problem.

**Keep root-causing before you act only when** acting might make it worse or destroy the evidence — specifically, if there's any signal of *key compromise* (the [architecture lesson](./lessons/L10-build-vs-buy-incident-response.md)'s domain). Revocation and re-issuance in a compromise scenario are not reversible-in-place mitigations; rushing them without understanding scope can leave a compromised key trusted or revoke the wrong thing. That's the one case where the diagnosis gates the action.

**Preserve evidence while you stabilize.** Before you roll back or re-issue, *capture the broken state* — save the served chain (`s_client -showcerts` output), the exact timestamps, the failing client's error, the renewal system's state, the OCSP staple if relevant. This costs sixty seconds and it's the difference between a real postmortem and a shrug. The failure will vanish the instant you deploy the fix, and cert bugs are notorious for being un-reproducible after the fact (the boundary has passed, the clock got fixed, the staple refreshed). Grab the artifact, *then* stabilize. The expiry lesson's mandate stands: reaching the incident at all triggers a blameless postmortem, and the postmortem is only as good as the evidence you thought to preserve while the service was still broken.

The judgment in one line: **stabilize on the wire, preserve the evidence, root-cause from safety — and only invert that order when a leaked key means the fast fix could be the wrong one.**

## See also

- [tools.md](./tools.md) — the instruments this playbook reaches for at each step
- [concepts.md](./concepts.md) — the ten-rung ladder the failure taxonomy maps onto
- [L04 — The TLS Handshake: Where Validation Happens](./lessons/L04-tls-handshake-validation.md) — the validation checklist whose steps these bugs violate
- [L05 — Expiry and Rotation](./lessons/L05-expiry-and-rotation.md) — the deep dive on the domain's signature failure mode
- [L06 — Revocation: CRL, OCSP, Stapling](./lessons/L06-revocation-crl-ocsp-stapling.md) — the model behind the stale-staple and revocation false trails
- [../incident-response/_index.md](../incident-response/_index.md) — the general mitigate-first / preserve-evidence discipline this domain is a sharp instance of
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — the monitoring and on-call practice that catches these before they page
- [../debugging/_index.md](../debugging/_index.md) — the general bisection and systematic-debugging methods specialized here to a linear chain of trust
