# L08 — mTLS: Mutual TLS and Certificate-Based Service Identity

## Intuition

Ordinary TLS is a one-way ID check: the client looks at the server's badge and decides whether to trust it. Nobody checks the client's badge — the server just lets anyone with a browser connect. That's fine for a public website where "anyone" is exactly the intended audience.

Service-to-service traffic is a different problem. `orders-service` doesn't want to accept requests from "anyone" — it wants requests from `payments-service`, `api-gateway`, and nothing else, including nothing an attacker who's landed a shell inside the cluster can fake by just curling the endpoint. mTLS is TLS with the badge check happening in both directions: the server presents a certificate and the client presents one too, and each side cryptographically verifies the other before a byte of application data moves. Flip the handshake around, and a certificate stops being "proof this website is legit" and becomes "proof this specific workload is who it claims to be" — a machine identity card that a caller can't forge without the private key, and can't replay from a stolen log line the way a bearer token can be replayed from a stolen log line.

The mental shift this lesson is really about: **identity for humans is usually a token you carry; identity for workloads at scale is a certificate that gets reissued so often it's barely worth stealing.** A leaked JWT is often valid for its full lifetime wherever it's replayed. A leaked workload certificate with a one-hour TTL is a liability window measured in minutes, not a standing credential. That property — short-lived, automatically rotated, cryptographically bound to a TLS session instead of a bearer string — is what makes mTLS the backbone of zero-trust service meshes instead of just "TLS but fancier."

## What's actually happening

### Extending the handshake: who proves what, and when

Recall the L04 handshake: `ClientHello` → `ServerHello` + server `Certificate` → server `CertificateVerify`/key exchange → client validates the chain, hostname, and validity window → `Finished`. mTLS inserts one more exchange into that flow (TLS 1.2 and 1.3 both support it, wire details differ slightly):

1. `ClientHello` — client proposes ciphers, versions, extensions as normal.
2. `ServerHello` + server `Certificate` — server presents its own cert chain, same as always.
3. **`CertificateRequest`** — the server explicitly asks the client to authenticate too. This message carries the list of acceptable client-CA distinguished names (or, more commonly in service mesh setups, is configured to accept anything chaining to the mesh's private root — see L09).
4. **Client `Certificate`** — the client sends its own cert chain in response.
5. **Client `CertificateVerify`** — the client signs a transcript hash of the handshake so far with its private key. This is the step that proves *possession*, not just presentation — sending a certificate alone proves nothing (certs are public data); signing a fresh, session-specific value with the matching private key proves the client actually holds that key right now, for this connection.
6. Both sides derive session keys and send `Finished`. The server independently validates the client's chain (issuer trust, validity window, revocation/short-TTL freshness) before accepting the connection — exactly the same four checks from L01/L04, just run by the server against the client instead of the reverse.

If the client can't produce a valid cert, or its `CertificateVerify` signature doesn't check out, the server aborts the handshake before any application data is exchanged. This is the load-bearing detail: **authentication failure in mTLS happens at the transport layer, before your application code runs.** A misconfigured or compromised caller doesn't get to send a malformed HTTP request that your app has to defensively parse and reject — it never gets a TLS session at all.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: ClientHello
    Server-->>Client: ServerHello and server Certificate
    Server-->>Client: CertificateRequest
    Client->>Server: Client Certificate
    Client->>Server: CertificateVerify, signed handshake transcript
    Client->>Server: Finished
    Server-->>Client: Finished, session established
```
*mTLS inserts CertificateRequest and a client-side CertificateVerify into the L04 handshake — the server aborts before any application data if either is missing or invalid.*

You can watch this happen from the command line. Given a server that requires client certs:

```bash
# Fails during the handshake — server sends CertificateRequest, client has nothing to offer
openssl s_client -connect orders-service.internal:8443
# ... 140 bytes ... SSL alert number 42 (bad certificate) or similar, connection closed before any HTTP request is sent

# Succeeds — client presents its cert + key, completes CertificateVerify
openssl s_client -connect orders-service.internal:8443 \
  -cert payments-service.crt -key payments-service.key \
  -CAfile trust-bundle.pem
# ... Verify return code: 0 (ok) ... now you can pipe an HTTP request into this session
```

The first command never reaches your application's routing or auth middleware — there's no request to reject, because there's no session. That's the whole point: pushing identity verification below the application layer means a compromised or careless app can't accidentally skip it the way it could skip an `if not authenticated: reject` check.

### Certificate-based identity vs token-based identity

Both are valid ways to answer "who is calling me," and most real systems use both at different layers (mTLS for east-west transport identity, JWTs/OAuth tokens for user-level or fine-grained claims carried inside that transport). They trade off differently:

| Property | Certificate (mTLS) | Bearer token (API key / JWT) |
|---|---|---|
| Binding | Bound to the TLS session via `CertificateVerify` — can't be replayed on a different connection | Bearer semantics — whoever holds the string can use it, full stop, on any connection |
| Lifetime at scale | Designed to be short-lived (minutes–hours) and auto-rotated; short lifetime is cheap because issuance is automated | Often long-lived (JWT exp minutes-hours, API keys frequently months-years) because reissuance is a human/app flow, not infrastructure |
| Revocation | Mostly solved by *not renewing* (L06) rather than CRL/OCSP at this scale | Requires a token blocklist/introspection call, or waiting out the exp |
| Carries claims/authz? | Weakly — SAN/URI SAN can encode an identity string, but it's not designed for rich claims | Strongly — JWT payload can carry scopes, roles, tenant IDs directly |
| Operational cost | Needs a CA, issuance automation, and rotation tooling (SPIRE, mesh CA, cloud-native workload identity) | Needs a secrets store/rotation policy (L on secrets-management), simpler to bootstrap but easy to under-invest in rotation |
| Best fit | Service-to-service transport identity, zero-trust network segmentation | User-facing auth, API access with fine-grained scopes, cases needing rich claims |

The practical pattern in a mature system: mTLS establishes *which workload* is on the other end of the socket (coarse, transport-level, cheap to rotate), and an authorization layer (Istio `AuthorizationPolicy`, OPA, or app-level middleware) decides *what that workload is allowed to do*, often reading the SPIFFE ID or client cert SAN as the identity input. mTLS answers "who," not "what they can do" — conflating the two is a pitfall covered below.

### Workload identity issuance and rotation at scale

Human certificate issuance (L03) tolerates a human clicking through a CSR flow once a year. Workload issuance can't: a Kubernetes deployment might scale from 3 pods to 300 in an autoscaling event, each new pod needs a valid cert *before* it can accept mesh traffic, and none of it can involve a human. Two things have to be fully automated:

- **Issuance at boot.** A new workload instance needs a cert the moment it starts, tied to *that instance's* verified identity (not just "someone asked for a cert named orders-service" — that's just self-attestation, worthless as a security boundary). This is where **attestation** does the real work: proving *what* is asking, not just trusting *what it claims to be*. Kubernetes-native attestation might use the pod's service account token or its Kubernetes namespace + label as the selector; node attestation might use a cloud provider's instance identity document (AWS IMDS, GCP metadata) or a TPM-backed measurement.
- **Rotation without downtime.** Short TTLs (commonly 1 hour, sometimes as low as minutes) only work operationally if renewal happens automatically, well before expiry, and the new cert gets hot-swapped into live listeners without dropping in-flight connections. That means: a background process watches for the renewed cert (file change or an API push), reloads the TLS server/client config in-process, and — critically — doesn't tear down connections that were already established under the old cert, since a connection's identity was proven once at handshake time and doesn't need re-proving mid-stream (though long-lived connections may be periodically forced to re-handshake specifically to bound how long a stale identity is trusted).

**SPIFFE/SPIRE, concretely.** SPIFFE (Secure Production Identity Framework For Everyone) defines the identity format: a `SPIFFE ID` is a URI like `spiffe://prod.internal/ns/payments/sa/payments-service`, scoped to a **trust domain** (`prod.internal`). An `SVID` (SPIFFE Verifiable Identity Document) is that ID embedded in a credential — usually as a URI SAN in an X.509 leaf certificate (an X509-SVID), sometimes as a JWT (a JWT-SVID) for non-mTLS contexts. **SPIRE** is the reference implementation: a `SPIRE server` acts as the private CA and registry of identity policies ("this selector maps to this SPIFFE ID"); a `SPIRE agent` runs on every node, performs node attestation once, then continuously attests workloads on that node (checking Kubernetes selectors, Unix UID, Docker labels, etc.) and exposes identities to local workloads over a Unix-domain-socket **Workload API** — the workload never sees a shared secret, it just asks the local agent socket "who am I" and gets back a freshly minted, short-lived SVID plus the trust bundle needed to validate peers, automatically renewed before expiry with no app code needed to poll a CA over the network.

### Where mTLS lives: service mesh sidecar vs application-level

| | Service mesh (sidecar) | Application-level |
|---|---|---|
| Who terminates TLS | A proxy (Envoy/Linkerd-proxy) injected next to each workload; app talks plaintext to `localhost` | The app process itself, via its language's TLS library |
| Cert issuance/rotation | Handled transparently by the mesh control plane (Istio's `istiod`, Linkerd's identity service) pushing certs to the sidecar over SDS (Secrets Discovery Service); zero app code | App must integrate a client library (e.g., SPIFFE Workload API client, or hand-rolled cert-reload logic) |
| Consistency across languages | Uniform — every service gets the same mTLS behavior regardless of language | Reimplemented per language/service; easy for one service to drift or get it wrong |
| Blast radius of a bug | A mesh-wide bug affects everything, but it's one codebase to audit and patch | A bug is scoped to one service, but there may be N slightly different implementations to audit |
| Overhead | Extra hop (app → localhost sidecar → network → peer sidecar → peer app), extra proxy process per pod | No extra hop, but every team owns its own TLS correctness |
| Good fit | Kubernetes-heavy shops with many polyglot services, want a single security control point | Small number of services, one language/runtime, or environments where sidecars aren't viable (serverless, some edge/embedded contexts) |

Most organizations running a real service mesh (Istio, Linkerd, Consul Connect) default to sidecar-terminated mTLS specifically because it removes TLS correctness from every application team's plate — but it doesn't remove the *architecture* decision of trust domains, attestation, and rotation policy, which still has to be designed explicitly (that design is this lesson's artifact).

When there's no sidecar — a serverless function, an embedded device, a service on a platform where injecting a proxy isn't viable — the application has to do this itself. In Go, the pattern that avoids "restart the process to pick up a renewed cert" is a dynamic certificate loader wired into `tls.Config`:

```go
// Server side: GetCertificate is called fresh on every handshake, so a
// background goroutine can swap the in-memory cert/key whenever SPIRE's
// Workload API (or a file-watcher on the mounted SVID) delivers a new one.
tlsConfig := &tls.Config{
    ClientAuth: tls.RequireAndVerifyClientCert,
    ClientCAs:  trustBundlePool,          // updated the same way on rotation
    GetCertificate: func(_ *tls.ClientHelloInfo) (*tls.Certificate, error) {
        return currentCert.Load().(*tls.Certificate), nil
    },
    VerifyPeerCertificate: func(_ [][]byte, verifiedChains [][]*x509.Certificate) error {
        peerURI := verifiedChains[0][0].URIs[0].String()
        if peerURI != "spiffe://prod.internal/ns/orders/sa/orders-service" {
            return fmt.Errorf("unexpected peer identity: %s", peerURI)
        }
        return nil
    },
}
```

Two things worth calling out in that snippet: `GetCertificate` (not a static `Certificates: []tls.Certificate{...}`) is what makes zero-downtime rotation possible in-process — no restart, no dropped listener, just an atomic pointer swap picked up on the *next* handshake. And `VerifyPeerCertificate` is doing the identity check the mesh's `AuthorizationPolicy` would otherwise do for you — chain validation alone (`RequireAndVerifyClientCert`) only proves the peer belongs to the trust domain, not that it's the *specific* peer you meant to allow, which is exactly the gap called out in Pitfalls below.

## The workflow

1. **Define the trust domain and identity naming scheme.** Decide the SPIFFE-style (or mesh-native equivalent) identity format before issuing anything — e.g., `spiffe://prod.internal/ns/<namespace>/sa/<service-account>`. This is a naming decision with security consequences: it's what authorization policies will match against.
2. **Stand up the workload CA.** Either a mesh control plane's built-in CA (Istio `istiod`), or SPIRE server as a dedicated workload CA, itself typically an intermediate under a private root (L09) so the workload-issuing key is isolated from the root.
3. **Configure attestation.** Wire node attestation (how does the CA trust *this node* to ask for identities at all) and workload attestation (how does the local agent verify *this specific process* is who it claims to be) — Kubernetes service account + namespace selectors are the common baseline.
4. **Turn on mTLS at the listener** for each workload — require client certs, set the trusted client-CA bundle to the mesh's own trust bundle, and pick strict vs permissive mode deliberately (see Pitfalls).
5. **Wire identity into authorization**, not just authentication — a policy engine (Istio `AuthorizationPolicy`, OPA, or app middleware) that maps "this SPIFFE ID may call this SPIFFE ID on this path/method" instead of "any valid mesh cert may call anything."
6. **Automate rotation and prove it's zero-downtime** — test what happens to an in-flight long-lived connection (gRPC streams, keep-alives) when the underlying cert expires and rotates mid-stream.
7. **Plan containment before you need it** — define, in writing, how a single compromised workload identity gets revoked/contained without a full trust-domain rebuild.

## Produce the artifact

**Scenario.** A small system: `api-gateway` (public-facing), `orders-service`, and `payments-service`, running as separate Kubernetes deployments in one cluster, one trust domain, using a service mesh (Istio-style) for the mTLS layer.

### 1 — How each workload gets a cert

```
                    ┌─────────────────────┐
                    │   Root CA (offline,  │   <- L09: root key kept offline,
                    │   HSM-backed)        │      never touches the cluster
                    └──────────┬───────────┘
                               │ signs
                    ┌──────────▼───────────┐
                    │  Workload Issuing CA  │   <- lives as istiod / SPIRE server,
                    │  (intermediate)       │      online, issues short-lived leafs
                    └──────────┬───────────┘
             issues SVID │     │ issues SVID │ issues SVID
                         ▼     ▼             ▼
                 api-gateway  orders-svc   payments-svc
                 pod sidecar  pod sidecar  pod sidecar
```

- The **root CA** is generated once, kept offline (or in an HSM), and only ever signs the intermediate — mirrors L09's root/intermediate separation, applied to a workload-CA use case instead of a public-TLS use case.
- The **workload issuing CA** (`istiod`, or a SPIRE server) is the only thing online, and its sole job is minting short-lived leaf SVIDs for attested workloads.
- Each pod's sidecar proxy, at startup, presents its Kubernetes service account token to the issuing CA (or, in SPIRE terms, the local SPIRE agent performs a Kubernetes workload attestation using the pod's namespace + service account as selectors) and receives back an SVID whose URI SAN is exactly `spiffe://prod.internal/ns/<ns>/sa/<service-account>` — e.g., `spiffe://prod.internal/ns/payments/sa/payments-service`.
- Nobody hand-generates a CSR for a pod. Identity is a function of "which Kubernetes namespace/service-account scheduled this pod," verified by the platform (kube-apiserver-issued, cryptographically bound service account tokens), not by anything the pod itself claims.

If SPIRE is the issuing CA rather than the mesh's built-in one, the registration step that maps "this Kubernetes selector" to "this SPIFFE ID" is explicit and auditable, not implicit:

```bash
spire-server entry create \
  -parentID spiffe://prod.internal/ns/spire/sa/spire-agent \
  -spiffeID spiffe://prod.internal/ns/payments/sa/payments-service \
  -selector k8s:ns:payments \
  -selector k8s:sa:payments-service \
  -ttl 3600
```

That one entry is the entire trust decision for `payments-service`'s identity, in one auditable line: *any pod scheduled with namespace `payments` and service account `payments-service` gets this exact SPIFFE ID, with SVIDs capped at a 1-hour TTL.* Deleting this entry is also the fastest surgical revocation lever available (see containment, below) — no new SVID will be issued to that selector again until it's recreated.

### 2 — Rotation without downtime

- SVID TTL: **1 hour**, renewed automatically once ~50% of the TTL has elapsed (a 30-minute renewal window gives ample retry margin against transient CA unavailability).
- The sidecar holds the new cert and the old cert simultaneously during the overlap window; TLS listeners are reconfigured via SDS (a push, not a restart) so new connections immediately use the new cert while connections already established under the old cert are left alone until they naturally close or are periodically cycled.
- Long-lived gRPC streams between `orders-service` and `payments-service` are configured with a max connection age (e.g., `MAX_CONNECTION_AGE_GRACE`) so no single connection outlives more than roughly 2 rotation cycles — bounding how long a connection can run under an identity that's since been renewed, without abrupt drops (graceful GOAWAY, drain, reconnect).
- Rotation failure mode is explicitly handled: if the issuing CA is unreachable when a renewal is due, the sidecar keeps serving the still-valid (not-yet-expired) cert and retries renewal with backoff — it does not fail closed the instant renewal fails, only once the cert actually expires. This is deliberately the same "renew well before expiry, treat lateness as degraded not fatal" posture as L05/L07, compressed from a 90-day/30-day cadence down to a 60-minute/30-minute one.

### 3 — Containing a compromised workload cert

- **Blast radius is bounded by authorization, not just authentication.** Even though every workload in the trust domain can complete an mTLS handshake with every other workload (they all chain to the same root), an `AuthorizationPolicy` restricts `payments-service`'s *listener* to only accept calls from `spiffe://prod.internal/ns/orders/sa/orders-service` and `spiffe://prod.internal/ns/gateway/sa/api-gateway` — a compromised `orders-service` identity cannot call anything it wasn't already explicitly permitted to call, even though mTLS alone would have let it dial any service. Concretely, on a mesh, that's two objects: one turning mTLS on (`PeerAuthentication`), one deciding who's allowed through it (`AuthorizationPolicy`):

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: payments
spec:
  mtls:
    mode: STRICT           # reject any non-mTLS connection outright
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-callers
  namespace: payments
spec:
  selector:
    matchLabels:
      app: payments-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "spiffe://prod.internal/ns/orders/sa/orders-service"
              - "spiffe://prod.internal/ns/gateway/sa/api-gateway"
      to:
        - operation:
            methods: ["POST"]
            paths: ["/v1/charge", "/v1/refund"]
```

Notice the `AuthorizationPolicy` is doing two layers of narrowing at once: *who* (the SPIFFE principal) and *what* (method + path). A compromised `api-gateway` identity can call `/v1/charge`, because that's a legitimate call it was always allowed to make — but it can't call an undocumented internal admin endpoint on `payments-service` that was never granted to its principal, even over a perfectly valid mTLS connection. This is the artifact's actual containment boundary in normal operation, before any revocation action is taken.
- **Primary containment: let the short TTL do the work.** Because SVIDs live for 1 hour, a compromised cert is a self-expiring liability — worst case, the attacker has a valid identity for under an hour, not until a human notices and revokes a long-lived cert.
- **Explicit revocation for the urgent case.** If compromise is detected mid-window, remove the workload's registration/attestation entry from the issuing CA (SPIRE: delete the registration entry; mesh CA: delete/rotate the service account token backing it) so the *next* renewal attempt is refused — combined with killing the compromised pod so its current still-valid cert stops being usable at all once the pod is gone. For a genuinely urgent case (identity actively being abused right now, can't wait for the pod kill to propagate), roll the workload issuing CA's intermediate key and force a trust-bundle push to every sidecar — this immediately invalidates every outstanding SVID mesh-wide, a blunt but fast circuit breaker, used only when surgical revocation isn't fast enough.
- **Write down the actual containment SLA**, don't leave it implicit: e.g., "a reported compromised workload identity has its registration entry deleted within 5 minutes and its pod terminated within 10; full trust-bundle rotation is a last resort with an expected mesh-wide handshake disruption of under 60 seconds." That number is what an incident-response runbook (see the corpus `incident-response` guide) actually needs, not just "we use short-lived certs so it's fine."

## Pitfalls

- **mTLS without authorization is just "authenticated open access."** Turning on mTLS proves *who* is calling, but if every workload's cert chains to the same trust bundle and nothing checks the SAN/SPIFFE ID against an allowlist, any compromised workload can call any other workload — you've built a very expensive way to accept connections from anyone already inside the perimeter. mTLS is necessary, not sufficient; pair it with an explicit authz policy that reads the peer identity.
- **Permissive mode left on indefinitely.** Istio's `PERMISSIVE` mode (accept both mTLS and plaintext, useful during migration) is meant to be a temporary bridge while onboarding services — left on permanently, any workload that never got mTLS wired up silently keeps working over plaintext, and nobody notices because nothing errors. Flip to `STRICT` per-namespace as each service is confirmed, and alert on any plaintext connections still landing on a supposedly-STRICT listener.
- **Sidecar-to-app localhost hop assumed encrypted.** In the mesh model, the sidecar terminates mTLS with the *peer's* sidecar — the hop from the local sidecar to the app process over `localhost` is plaintext by design (and that's normally fine, it never leaves the pod's network namespace). Teams sometimes assume "we have mTLS" means every hop everywhere is encrypted, including intra-pod, and are surprised when a shared-node sniff or a misconfigured additional container inside the same pod can see plaintext traffic.
- **TTL too long defeats the design.** An SVID issued for 90 days because "renewal seemed risky" reintroduces every expiry/outage risk from L05 and every revocation-gap risk from L06, at which point you've built all the operational complexity of workload PKI with none of its main safety benefit. If rotation isn't reliably automated, that's the thing to fix — not the TTL.
- **Clock skew breaks short-lived certs first.** A 1-hour TTL leaves almost no margin for NTP drift; a node even a few minutes out of sync can reject a technically-valid cert as not-yet-valid or already-expired. Short-lived workload PKI raises the bar on infrastructure hygiene (NTP/chrony monitoring) that longer-lived public certs mostly let you ignore.
- **Weak attestation undermines the whole chain.** If "prove you're `payments-service`" boils down to "you can read a file every pod on this node can read," or a shared bootstrap token, then a compromised neighbor pod (or a compromised node) can mint itself the identity of anything scheduled there. The strength of the identity is bounded by the strength of the attestation step, not by the elegance of the cert format on top of it.
- **Forgetting to validate the peer identity, only the chain.** Just like the hostname-matching gap in L04, it's possible to correctly validate that a client cert chains to a trusted CA and still forget to check that its SAN/SPIFFE ID matches who you actually expected to call you — accepting "a valid mesh member" when you meant to accept "specifically `orders-service`."
- **Single flat trust domain, single intermediate, no segmentation.** Every workload sharing one issuing CA with no scoping means a single compromised signer can mint an identity for literally anything in the system. For anything beyond a small, uniformly-trusted system, segment trust domains (e.g., per environment, per security tier) the same way L09 segments root vs intermediate — blast radius of a CA compromise should be smaller than "everything."
- **Treating mTLS as an encryption checkbox and stopping there.** Some teams turn on mTLS purely to satisfy a "traffic must be encrypted in transit" compliance line item, verify the padlock, and never wire the peer's identity into any authorization decision at all. That gets you encryption — a real, non-trivial win — but forfeits the actual reason mTLS exists over plain TLS-with-a-shared-secret: strong, per-workload identity you can build authz on. If nothing downstream reads the SPIFFE ID/SAN, you paid the operational cost of mutual auth for the value of one-way TLS.
- **Expecting CRL/OCSP to be the revocation story at workload scale.** A fleet issuing fresh 1-hour certs to hundreds of replicas an hour would make a CRL grow and refresh faster than most infrastructure can serve it, and OCSP responders become a hot dependency in the handshake path for every service call (see L06's discussion of why short TTLs displace revocation infrastructure rather than complementing it). At workload scale, "don't renew" is the revocation mechanism; CRL/OCSP-style out-of-band revocation is reserved for the rare urgent case, not the default path.

## Terms used

- **mTLS (mutual TLS)** — TLS extended so the client also presents and proves possession of a certificate, authenticating both sides of the connection.
- **`CertificateRequest` / `CertificateVerify`** — the TLS handshake messages that solicit a client cert and prove the client holds the matching private key, respectively.
- **Workload identity** — a cryptographic identity issued to a running service instance (not a human), typically short-lived and machine-issued.
- **SPIFFE (Secure Production Identity Framework For Everyone)** — a spec defining a URI-based identity format (`spiffe://trust-domain/path`) for workloads.
- **SVID (SPIFFE Verifiable Identity Document)** — a credential (X.509 leaf cert or JWT) carrying a SPIFFE ID, issued to an attested workload.
- **Trust domain** — the namespace a set of SPIFFE IDs belongs to; roughly, the scope one workload CA is authoritative over.
- **SPIRE (the SPIFFE Runtime Environment)** — the reference SPIFFE implementation: a server (CA + registry) and per-node agents that attest and deliver SVIDs.
- **Workload attestation / node attestation** — the process of verifying *what* is asking for an identity (workload-level: this specific process/pod; node-level: this specific machine) before issuing a credential.
- **Workload API** — the local (typically Unix-socket) API a workload uses to fetch its own SVID and the trust bundle needed to validate peers, without ever touching a long-lived shared secret.
- **Service mesh sidecar** — a proxy (Envoy, linkerd-proxy) injected alongside each workload that transparently terminates mTLS on the workload's behalf.
- **SDS (Secrets Discovery Service)** — the Envoy-ecosystem protocol used to push rotated certs/keys into a running proxy without a restart.
- **STRICT / PERMISSIVE mode** — Istio's terms for whether a listener requires mTLS or also accepts plaintext; PERMISSIVE is meant as a migration bridge, not a steady state.
- **Bearer credential** — a credential (API key, JWT) usable by whoever holds the string, contrasted with a certificate's session-bound `CertificateVerify` proof of possession.

## Going deeper

- **RFC 8446 (TLS 1.3), §4.3.2** — the formal `CertificateRequest`/`CertificateVerify` mechanics this lesson's handshake walkthrough is based on.
- **SPIFFE and SPIRE specs** (spiffe.io) — the identity format and reference architecture referenced throughout; worth reading the SPIFFE ID and trust domain specs directly if you're designing a real workload-identity system.
- **Istio's security documentation** on `PeerAuthentication` and `AuthorizationPolicy` — the concrete API surface for the STRICT/PERMISSIVE and identity-based-authz points made above, if Istio specifically is your mesh.
- Corpus: `../kubernetes/_index.md` for the service-account/attestation substrate this lesson leans on; `../networking/_index.md` for the transport-layer context around the handshake; `../authorization/_index.md` for how to actually design the "who can call whom" policy layer mTLS identity feeds into; `../secrets-management/_index.md` for how the private keys backing these certs get generated/stored/never-exported; `../threat-modeling/_index.md` and `../incident-response/_index.md` for structuring the containment-SLA exercise in the artifact as a real runbook.
- Previous lesson (L07, `./L07-acme-and-automation.md`) is the same "automate issuance and renewal" idea applied to public-facing server certs; this lesson is that same instinct pushed further — shorter TTLs, mutual auth, and an attestation step instead of a domain-control challenge.
- Next lesson (L09, `./L09-private-ca-hsms.md`) zooms into the CA sitting behind all of this: how you'd actually build and operate the root/intermediate hierarchy a workload-issuing CA depends on, including HSM-backed root key custody and governance (CP/CPS) for an internal PKI, not just a public one.
