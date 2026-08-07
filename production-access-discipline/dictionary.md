# Dictionary — Production Access Discipline

Every term this guide uses, in one place. This dictionary is about **the human path to production** — who can
reach it, through what, proven how, and what it costs to get wrong. It does not re-teach storing secrets (see
[secrets-management](../secrets-management/_index.md)), what environments are (see
[environments](../environments/_index.md)), how to change things safely once you're in
(see [processes/safe-change](../processes/safe-change/_index.md)), threat modeling
(see [threat-modeling](../threat-modeling/_index.md)), general networking
(see [networking](../networking/_index.md)), or Tailscale mechanics specifically
(see [tailscale](../tailscale/_index.md)).

Where a term names a habit that marks an unmanaged access regime, it is flagged **RED FLAG** — not "be more
careful," a structural problem with a structural fix, covered in [L02](./lessons/L02-red-flags-catalogued.md).

---

## Identity & Accounts

### Account lifecycle
The full span of an identity's existence: provisioned, granted roles, used, and — the part everyone forgets —
deprovisioned. It exists so that access maps to a person's actual employment status, not to whether anyone
remembered to clean up. The common mistake is treating provisioning as the whole job and offboarding as an
afterthought; a regime is only as good as its worst-maintained offboarding step.

### Attribution
The property that every privileged action can be traced to one named human being, not to a role, a team, or a
shared login. It is the entire point of identity-based access — without it, "who touched production at 03:00" has
no answer. People get this wrong by conflating attribution with logging: a log line that says "admin" logged in
proves nothing if five people share the admin password.

### Authentication
Proving *who* you are — a password, an MFA prompt, a certificate. It answers identity, not permission. The mistake
is treating strong authentication as sufficient on its own: a perfectly authenticated session on a shared account
still can't answer "who did this," because authentication proved the credential, not the person holding it that day.

### Authorization
Deciding *what* an already-authenticated identity is allowed to do. It's a separate axis from authentication and
must be evaluated per-action, not once at login — a common mistake is granting broad standing authorization at
the door and never re-checking it for the rest of the session.

### Break-glass account
See [Break-glass account](#break-glass-account-1) under Elevation & Approval — cross-referenced here because it's
also an identity concept: a deliberately separate, independently credentialed identity for the case where the
normal identity system itself is down.

### Federated identity
An identity that lives in one system (your SSO/IdP) and is trusted by many downstream systems, instead of a
separate username/password per system. It's what makes SSO possible and what makes offboarding a single action —
disable one identity, lose access everywhere. The mistake is federating everything except the one legacy system
that "doesn't support SSO," which quietly becomes the weakest link.

### Human identity
An account that represents one specific person, as opposed to a service account or workload identity representing
a piece of software. Every privileged human action should trace to one of these. Conflating human and service
identities — a person authenticating "as" a service account to get broader access — destroys attribution.

### Identity provider (IdP)
The system of record for who someone is — Okta, Entra ID, Google Workspace, etc. — that other systems federate
trust to via SSO. It's the single front door everything else should route through. The mistake is standing up
access paths that bypass the IdP "just this once," which is how shared accounts get created in the first place.

### Least privilege
Granting an identity only the access it needs for its current task, not the broadest role that would cover every
future one. It bounds blast radius before anything goes wrong, rather than relying on people to be careful after
the fact. The common failure is granting admin "to save time" and never revisiting it.

### MFA (multi-factor authentication)
A second proof of identity beyond a password — a hardware key, an authenticator app, a push prompt — required
before authentication succeeds. It's the cheapest large reduction in credential-theft risk available and should be
mandatory for anything privileged, not optional for anyone. The mistake is treating MFA as covering login only and
skipping it on step-up moments like elevation or break-glass activation.

### Named account
An account tied to one specific human, as opposed to a generic or role-based login ("admin", "deploy-user"). It's
the prerequisite for attribution. **RED FLAG** if any account with production access isn't traceable to exactly
one person.

### Offboarding
Revoking every credential, role, and standing session a departing person held. The test of a good access regime is
whether offboarding is a single click (disable the federated identity) or a scavenger hunt across a dozen systems
for keys and tokens that were never centrally tracked. Long-lived local credentials are what turn offboarding into
a scavenger hunt.

### Root account
The account with unrestricted control over a system or cloud account — root on a Linux box, the root user in an
AWS account. It should almost never be used directly for day-to-day work; it exists as a fallback, not a daily
driver. **RED FLAG**: routine work performed as root instead of through a named account with sudo.

### Service account
A non-human identity used by an automated process — a deploy pipeline, a monitoring agent — to authenticate to
other systems. It's for machine-to-machine access, not for a human to "borrow" when their own access is inconvenient.
The mistake is a person using a service account's credentials to get around a personal access restriction, which
erases attribution.

### Shared account
**RED FLAG.** One login used by multiple people — "the admin account," "the deploy user everyone knows the
password to." It feels efficient and low-friction; it actually means no individual action is attributable, the
credential can't be revoked for one person without breaking it for everyone, and it silently outlives every
person who ever had the password, including people who left the company. The structural fix is a named account
per person plus SSO, not a stricter policy about who's "allowed" to use the shared one.

### Single sign-on (SSO)
Authenticating once against a central identity provider and using that session to access many downstream systems,
instead of maintaining separate credentials per system. It's the practical foundation everything else in this
guide sits on: revoke the SSO identity and every downstream access path closes at once. The mistake is assuming
SSO alone is "zero trust" — SSO establishes identity, not per-request authorization or session brokering.

### Sudo
The mechanism for a named user to run a privileged command under their own login, rather than logging in as root.
It exists so elevated actions still land in the audit log under a real name. The thing to verify, not assume: that
sudo actions actually show up in the auth log attributed to the person, not just as an anonymous "root" entry.

### Workload identity
An identity assumed by running code — a pod, a function, a VM — rather than by a human or a static service-account
key, typically issued short-lived credentials automatically by the platform. It's the machine-identity equivalent
of short-lived-everything (see [L05](./lessons/L05-short-lived-everything.md)): no static secret sitting in
config, no key to rotate by hand. The mistake is falling back to a long-lived static key "because it's easier to
set up" once, and never migrating off it.

---

## The Access Layer

### Access broker / access plane
A system that sits between a human and the resource they want to reach, making a per-connection decision about
identity and authorization rather than granting a standing network path. Teleport, Boundary, and Cloudflare Access
are all instances of this pattern. It's the structural answer to "how do I stop SSH-ing straight into prod": the
human never gets a direct path, only a brokered one.

### Agent-based access
An access model where a lightweight agent runs on the target host and receives connections only from an
authenticated control plane — AWS Systems Manager Session Manager works this way — so the host needs no open
inbound port at all. It's for closing inbound SSH/RDP entirely rather than merely restricting who can use it. The
limit worth knowing: it ties you fairly tightly to one cloud's control plane.

### AWS Systems Manager Session Manager
AWS-native agent-based access to EC2 instances with no open inbound ports required and integration into IAM and
CloudTrail logging. Strong choice if you're all-in on AWS; a poor fit for multi-cloud or hybrid estates since it
doesn't extend past AWS-managed compute.

### Azure Bastion
Managed jump-host-as-a-service for RDP/SSH into Azure VMs without giving those VMs a public IP. The Premium SKU
adds native session recording to a storage account, which matters because it's Microsoft's answer to the
bolted-on-logging problem: build recording into the managed service rather than requiring a separate tool. It's
still architecturally a bastion — a single hardened hop — just a managed one.

### Bastion host
A single hardened server that all administrative traffic passes through on its way to private resources — the
classic jump box. **RED FLAG in its unmanaged form**: it proves traffic passed through a host, not who did what
inside it, and it carries a permanent tax of patching, key rotation, bolted-on session logging, and untested
failover. Modern identity-aware alternatives (Teleport, Boundary, Cloudflare Access, Tailscale SSH) replace the
network hop with a per-identity brokered session. See [L04](./lessons/L04-the-access-layer.md).

### Boundary (HashiCorp)
Open-source identity-based session broker that authorizes and brokers connections to infrastructure without
exposing a standing network path, commonly paired with Vault so the session carries a dynamically issued,
short-lived credential rather than a static one. It's lighter-weight than Teleport and DIY-composable; it doesn't
ship the same turnkey session-replay UI out of the box.

### Clientless access
Access brokered through a browser or reverse proxy with no agent or VPN client installed on the user's device —
Cloudflare Access for web apps is the canonical example. It's for reducing what has to be installed and trusted on
an end-user machine. It generally covers HTTP(S) only; non-HTTP protocols (raw SSH, databases) need a client like
WARP or an SSH-aware proxy instead.

### Cloudflare Access
Zero-trust reverse-proxy access control for web applications: a request hits Cloudflare's edge, gets
authenticated against your identity provider, and is authorized per-app before ever reaching the origin. It's for
gating internal web tools without a VPN. It doesn't natively broker raw SSH/DB sessions — that's what WARP is for.

### Cloudflare Tunnel (cloudflared)
An outbound-only tunnel daemon that exposes an internal service to Cloudflare's edge without opening any inbound
port on the host. It's how you put a droplet's services behind Access/WARP without ever exposing the droplet's own
IP. The worked example in [L04](./lessons/L04-the-access-layer.md) uses exactly this to close SSH port 22.

### Identity-aware proxy (IAP)
The general pattern all the current access-layer tools implement: authorize and broker each connection based on
who the user is right now, not based on which network segment their packet arrived from. It's the replacement for
"if you're on the VPN, you're trusted." The mistake is standing one up and still leaving a second, older path (a
bastion, a direct port) open behind it — the new control only helps if the old path is actually closed.

### Jump host
Synonym for bastion host in most usage — a host you hop through to reach another. See [Bastion host](#bastion-host)
for the tradeoffs.

### Reverse tunnel
A connection initiated outbound from the private resource to a public broker, which then routes inbound traffic
back through it — the mechanism behind cloudflared and Teleport's proxy model. It's for reaching a private host
without opening any inbound port on that host at all, which is why it replaces "open port 22 to the world" rather
than just restricting who can hit it.

### Tailscale SSH
SSH access brokered by Tailscale's control plane over a WireGuard mesh network (a "tailnet"), gated by ACLs rather
than by distributing and managing `authorized_keys` files. It's a practical single-engineer-scale answer to
identity-based SSH: join the tailnet, get an ACL rule, connect — no key management. See
[tailscale](../tailscale/_index.md) for the networking mechanics.

### Teleport
An identity-based access proxy covering SSH, Kubernetes, databases, RDP, and internal web apps behind one control
plane. It issues short-lived certificates instead of static keys, replaces a VPN perimeter with identity-aware
reverse tunnels, and unifies session recording and command-level audit logging across every protocol it fronts.
The most complete single-vendor option as of this writing; still a vendor lock-in decision worth making
deliberately.

### WARP (Cloudflare)
The client-side component of Cloudflare's zero-trust stack, extending Access-style per-identity authorization to
non-HTTP protocols — SSH, RDP, VNC, raw database connections. It's paired with Cloudflare Access when clientless
web-only coverage isn't enough.

### Zero trust network access (ZTNA)
The umbrella term for "authorize per-request based on identity and device posture, never on network location
alone." It's the philosophy the access-layer tools implement; it is not itself a product. The honest caveat worth
keeping (see [L07](./lessons/L07-network-level-defence.md)): many real-world "zero trust" rollouts still smuggle
in network trust zones and VPN-like re-authentication, so the label alone proves nothing — check what the
implementation actually does.

---

## Credentials & Lifetime

### API key
A static bearer credential used to authenticate to a service's API. Long-lived by default in most systems and
therefore subject to the same red flags as any static key — see [Static key](#static-key). Preferred replacement
where the provider supports it: session-bound or short-TTL tokens issued through federated auth.

### authorized_keys file
A per-server list of SSH public keys allowed to log in, the traditional way SSH access has been managed for
decades. It scales fine for a handful of servers and a handful of people; past roughly 15-20 engineers or more than
a few hosts it stops scaling — keys accumulate, nobody remembers to remove a departed engineer's key from every
host, and there's no central revocation. **RED FLAG at scale**: an `authorized_keys` file nobody has audited
recently. The replacement is an SSH certificate authority issuing short-lived certs. See
[L05](./lessons/L05-short-lived-everything.md).

### Certificate authority (SSH CA)
A central authority (Vault's SSH secrets engine, Teleport, step-ca, etc.) that servers are configured to trust; a
user authenticates once via SSO/MFA and receives a certificate signed by the CA, valid for a short window (often
15 minutes to 8 hours), instead of a permanent key distributed to every server. It's for making
"who still has access" answerable as "nobody, by default" — access expires on its own instead of requiring active
revocation.

### Credential sprawl
The accumulation of many static credentials — API keys, SSH keys, tokens — across systems and people over time,
with no single inventory of what exists or who holds it. It's the natural end state of never migrating to
short-lived credentials. The fix isn't a bigger spreadsheet; it's removing the standing credentials that make the
sprawl possible.

### Dynamic secrets
Credentials generated on demand by a broker (canonically HashiCorp Vault's secrets engines) for the exact duration
of a session, then automatically revoked — a database password minted for one query session and expired after,
rather than a shared connection string that never changes. It's the credential-lifetime half of what Boundary
pairs with for session brokering.

### Ephemeral credential
The general category: any credential that is issued for a bounded window and expires automatically rather than
requiring manual revocation. Short-lived SSH certificates, dynamic database secrets, and session-bound cloud role
assumptions are all instances of this. It's the target state this whole section is pushing toward — see
[L05](./lessons/L05-short-lived-everything.md).

### Key distribution
The operational work of getting a credential (an SSH public key, an API key) onto every system that needs to
trust it. It's the hidden cost that makes static-key regimes expensive to maintain and expensive to revoke — a CA
model removes key distribution entirely because trust is in the CA, not in per-host key files.

### Long-lived credential
**RED FLAG.** Any credential — an access key, a token, an SSH key — with no expiry or an expiry measured in
months/years. It feels convenient because it never needs refreshing; it's exactly what an attacker wants to steal,
because it keeps working long after the legitimate need for it has passed, and it's now treated as a compliance
liability in its own right, not just a risk. The structural fix is short TTLs plus JIT elevation, not "rotate it
more often by hand."

### Offboarding non-event
The design goal for credential lifetime: when someone leaves, there is nothing left to manually revoke because
nothing they held outlives a short TTL or a disabled SSO identity. It's the practical payoff of moving off static,
long-lived credentials.

### Personal access token (PAT)
A long-lived, user-scoped API token (common in GitHub, GitLab, and similar tools) that authenticates as a person
without going through SSO/MFA per use. **RED FLAG** when scoped broadly and left to sit indefinitely — it's a
static credential wearing a friendlier name, and it inherits every problem a long-lived credential has.

### Rotation
Periodically replacing a credential with a new one. It's a mitigation for static credentials, not a substitute for
making them short-lived by design — rotating a key every 90 days still leaves a 90-day static-key window; issuing
a certificate with a 1-hour TTL removes the window almost entirely.

### Secrets engine
A component (e.g., Vault's SSH or database secrets engines) that generates dynamic, short-lived credentials on
request rather than storing and handing back static ones. It's the mechanism behind "dynamic secrets" above —
distinct from a secrets *store*, which just holds static values securely (see
[secrets-management](../secrets-management/_index.md) for that adjacent concern).

### Session-bound credential
A credential valid only for the duration of one active session — role assumption tied to a broker's session, a
database credential minted for one connection — rather than reusable across sessions. It's what makes "who still
has access after they log out" a non-question.

### Short-lived certificate
A cryptographic credential (an SSH cert, a role-assumption token) with a TTL measured in minutes to hours, issued
by a CA or broker after identity verification. It's the concrete mechanism that replaces static
`authorized_keys` entries and long-lived API keys across this whole guide.

### Static key
**RED FLAG in general.** Any fixed, non-expiring credential — an SSH private key with no CA behind it, a cloud
access key pair, a hardcoded API token. Described bluntly in current guidance as the most widely used and least
managed credential class in infrastructure: easy to create, easy to forget about, and impossible to revoke
per-person once it's been copied anywhere. The fix is moving to certificate/token issuance with a short TTL.

### TTL (time to live)
The duration for which an issued credential or session remains valid before it automatically expires. It's the
single number that determines whether a leaked credential is a five-minute problem or a permanent one. Shorter is
safer and less convenient; the right value is a deliberate tradeoff, not zero and not "forever."

### Vault (HashiCorp Vault)
A secrets and dynamic-credential broker: stores static secrets securely and, more relevantly here, issues
short-lived dynamic credentials (SSH certs, database passwords, cloud role credentials) on request. Frequently
paired with Boundary, which brokers the session while Vault issues what the session authenticates with. Storing
secrets *in* Vault is [secrets-management](../secrets-management/_index.md) territory; issuing ephemeral access
credentials from it is this guide's concern.

---

## Elevation & Approval

### Activation window
The bounded time period, set at approval, during which an elevated role is actually usable before it
auto-expires — the practical unit JIT systems operate on (Entra PIM, AWS temporary elevated access). Shorter
windows shrink the blast radius of any single elevation.

### Approval workflow
An optional step in a JIT elevation flow requiring a second party to approve a request before it takes effect,
layered on top of MFA and written justification. It's for actions sensitive enough to want a second set of eyes,
not for every elevation — over-applying approval gates to routine work is how JIT gets worked around instead of
used.

### Auto-expiry
The property that an elevated privilege or credential reverts to inactive on its own, without anyone remembering
to revoke it. It's the thing that makes JIT and short-lived credentials actually safe in practice, since manual
revocation is the step that reliably gets skipped.

### Break-glass account (procedure)
An identity and procedure reserved for when the normal access system itself is unavailable — the SSO provider is
down, the access broker is unreachable. Done right, it's independently credentialed (no SSO dependency), attached
to no routine workloads, and configured to alert loudly the instant it's used, with a mandatory after-the-fact
review. **RED FLAG** if a break-glass account is quietly reused for convenience rather than genuine emergencies,
or if its use doesn't trigger an alert.

### Eligible role
A privileged role a person is entitled to activate but does not hold by default — the core idea behind Entra PIM
and AWS temporary elevated access. The person shows up in the system as "can become an admin," not "is an admin,"
until they explicitly activate it for a bounded window.

### Entra Privileged Identity Management (PIM)
Microsoft Entra ID's JIT feature: administrative roles are assigned as "eligible," and a user activates one by
completing MFA, typing a justification, and optionally waiting on an approver, typically going live within
30-60 seconds and expiring automatically. Requires Entra ID P2 licensing, which is worth flagging honestly as a
real adoption blocker for smaller organizations rather than assuming it's free.

### IAM Identity Center (AWS)
AWS's federated SSO layer for temporary, role-based access to AWS accounts, positioned as the replacement for
long-lived IAM users. Current guidance is direct: stop creating IAM users for human access, federate through
Identity Center instead, and reserve standalone IAM users for break-glass or for tools that structurally require
static keys.

### Just-in-time (JIT) access
Granting elevated privilege only for a bounded window, requested with a written reason and (optionally) an
approver, then automatically expired — as opposed to holding standing privileged access at all times. The target
answer JIT is built to produce for "who currently has admin" is "nobody, until someone requests it." See
[L06](./lessons/L06-jit-and-break-glass.md).

### Justification (written reason)
The short, mandatory explanation a user provides when activating an eligible role or requesting elevated access.
It exists to make elevation events reviewable after the fact — a one-line reason turns "someone had prod access
at 2am" into "someone had prod access at 2am *to fix the outage in ticket #482*." Skipping this field or accepting
free-text like "need access" defeats the point.

### Privileged access management (PAM)
The general discipline and category of tooling (Teleport, Boundary, CyberArk, and others) covering identity-based
brokered access, credential vaulting, JIT elevation, and session auditing together. It's the umbrella term for
most of what this guide teaches; individual products implement pieces of it differently.

### Standing access
**RED FLAG.** Privileged access held continuously, whether it's used today or not — a permanent admin role, an
always-active production SSH key. It's the opposite of JIT: instead of "eligible, activate when needed," it's
"active by default, forever." Standing access is what a leaked credential or a compromised laptop actually gets to
exploit; the less of it exists, the smaller that exploit is.

### Temporary elevated access
AWS's general term (via Identity Center partner integrations) for a request/approve/auto-revoke flow that grants
time-bound elevated permissions in an AWS account. Functionally the AWS-ecosystem instance of the JIT pattern
described generally above.

---

## Network & Segmentation

### Bind to localhost / private interface
Configuring a service (most importantly a database) to only accept connections from the local machine or a
private network interface, never from a public one. It's the single most concrete network-hardening step an
individual engineer can take — see the worked example in
[L07](./lessons/L07-network-level-defence.md). **RED FLAG**: a production database with a public IP and an open
port, reachable from anywhere on the internet given the right credential.

### Blast radius
How much damage one compromised credential, host, or session can do. It's the central quantity this whole guide
is trying to shrink — every control in it (short TTLs, JIT, network segmentation) is really an argument about
reducing blast radius rather than an argument about any single tool. See
[L01](./lessons/L01-deployment-makes-it-real.md).

### Closed port
A network port with no listener reachable from outside — the state you want production's administrative ports
(22, database ports) to be in from the public internet, verified by actually trying to connect from outside, not
by assuming a firewall rule works.

### Defense in depth
Layering independent controls (network segmentation, identity checks, short-lived credentials, monitoring) so that
a single failure — one leaked credential, one open port — isn't enough on its own to reach production. It's the
property that makes the difference between an incident and a catastrophe. The mistake is treating any one layer
(a VPN, an IAM policy) as sufficient on its own.

### Egress control
Restricting what a host or workload is allowed to call out to, not just what can call in. It's the question that
gets asked the night of an incident — "what could the compromised host reach outbound?" — and is routinely skipped
during normal operation because it feels like it's beyond scope. See [L07](./lessons/L07-network-level-defence.md).

### Lateral movement
An attacker using access gained on one host or credential to reach further hosts or systems inside the same trust
zone. It's why "the VPN got you onto the network, and the network trusted everything on it" is dangerous — network
segmentation and per-resource authorization exist specifically to block this path.

### Network segmentation
Dividing infrastructure into isolated zones so that reaching one part doesn't imply reaching another — a
compromised web server shouldn't have a network path to the production database. It's a companion control to
identity-based access, not a replacement for it; see [networking](../networking/_index.md) for the mechanics.

### Private networking
Running production resources (especially databases) on a network that has no route from the public internet at
all, reachable only through a private link, tunnel, or VPC peering. It's the precondition for "the database
should not be reachable from the internet, period" rather than "reachable but password-protected."

### Public IP exposure
**RED FLAG.** A production resource — a database, an admin panel, an SSH daemon — assigned a public IP and
reachable directly from the internet. The credential in front of it may be strong; the exposure itself is the
mistake, because it puts every future credential leak or vulnerability one step from production instead of several.

### Read replica
A copy of a production database kept in sync for read-only queries, used to route human ad-hoc investigation and
analytics reads away from the primary. It's for protecting the primary's write path and reducing the blast radius
of a human running a slow or wrong query — not a substitute for authenticating and authorizing who gets to query
it. See [L09](./lessons/L09-operating-without-standing-access.md).

### Statement timeout
A hard cap (commonly cited around 15 seconds for ad-hoc read-only investigation consoles) on how long a single
database query is allowed to run before it's killed. Paired with a read-only, replica-only console, it's a
concrete guardrail against a human's one-off query taking down or degrading a production database.

### Trust zone
A boundary within which traffic or identities are treated as inherently trusted once inside it — the thing
classic VPN perimeters and, honestly, many "zero trust" rollouts still create even while claiming not to. Naming
where your trust zones actually are (not where the marketing says they aren't) is a precondition for defense in
depth actually working.

### VPN perimeter
**RED FLAG as a sole control.** The model where connecting to a VPN grants broad network access, after which
authorization is effectively "in or out." It's now considered obsolete as a primary access control — VPN
credentials are a common phishing and credential-theft target, and once inside, lateral movement is often trivial.
The replacement is identity- and device-posture-based per-resource authorization (ZTNA), not a bigger VPN.

### Zero trust
See [Zero trust network access (ZTNA)](#zero-trust-network-access-ztna) above.

---

## Audit & Attribution

### Alerting on interactive login
Firing a notification the moment someone opens an interactive session on a sensitive host or account, rather than
only reviewing logs after the fact. It's cheap to set up (even a webhook to a phone) and turns "we'll notice
eventually" into "we noticed in real time" — see the break-glass push-notification pattern in
[L06](./lessons/L06-jit-and-break-glass.md).

### Auth log
The system log recording every authentication event on a host — logins, sudo escalations, key usage. It's the
first place to check "was this attributable to a named person," and the thing worth verifying explicitly rather
than assuming: does sudo really land here under a real username, not just as anonymous root?

### CloudTrail
AWS's service-level audit log of API calls and console actions across an account, including role assumptions and
break-glass account usage. It's the evidence trail that makes AWS's break-glass guidance ("no SSO dependency, but
alert loudly on any use") actually enforceable.

### Command-level logging
Recording not just that a session happened but every command run inside it. It's a step beyond session recording
in searchability — you can grep command logs for "did anyone run `DROP TABLE`" without replaying every terminal
session by hand. Teleport bundles this with session recording across SSH, Kubernetes, and database access.

### EventBridge alert
AWS's event-routing service, commonly wired to fire on break-glass account logins or sensitive role assumptions
picked up via CloudTrail. It's the concrete mechanism behind "alert loudly on any use" for AWS-hosted break-glass
accounts.

### Immutable audit trail
A log of privileged actions stored somewhere it cannot be edited or deleted by the same people whose actions it
records — typically shipped off-box to a separate system. It's for surviving the scenario where the compromised or
misused account is the one that would otherwise have write access to its own log.

### Off-box logging
Shipping authentication and command logs to a system separate from the host that generated them, so a compromised
or misbehaving host can't quietly erase its own evidence. It's a concrete, cheap step even at one-engineer scale —
see the droplet auth/sudo-log shipping task in [L08](./lessons/L08-audit-attribution-proof.md).

### Periodic access review
A recurring (commonly quarterly) exercise of actually looking at who holds what access and removing what's no
longer needed — not just generating a report that nobody acts on. The test of whether a review is real: does
anything actually get revoked as a result, or does the list just get re-approved every quarter?

### Session recording
Capturing a full interactive session (terminal replay, or a graphical recording for RDP) for later playback,
supported natively by Teleport across protocols and by Azure Bastion Premium for RDP/SSH into Azure VMs. It answers
"what did they actually do" in a way a simple auth-log line can't, at the cost of storage and, for some tools, a
separate recording pipeline to maintain.

### Sudo log
The specific log entries generated when a user escalates via sudo, ideally attributing the escalated command to
the real user who invoked it. Confirming this attribution actually works — rather than assuming it does — is
listed as a concrete practical step in [L03](./lessons/L03-identity-before-access.md).

### Terminal replay
A recorded interactive session played back exactly as it happened, keystroke by keystroke — the specific artifact
"session recording" produces for terminal-based (SSH) sessions, as distinct from a video recording used for
graphical (RDP) sessions.

---

## Operating Without Access

### Pipeline deploy
Deploying to production exclusively through an automated pipeline that a human triggers or merges into, rather
than a human logging in and running deploy commands by hand. It's the concrete alternative to "I SSH in and pull
the latest code" — the privileged action is encoded once in the pipeline instead of performed ad hoc by whoever's
on call. See [cicd-pipelines](../cicd-pipelines/_index.md) for the mechanics, and
[L09](./lessons/L09-operating-without-standing-access.md) for converting a recurring SSH task into one.

### RDS Proxy
AWS's managed connection-pooling proxy sitting in front of RDS databases, reducing the number of direct
connections (and therefore direct credentials) reaching the database instance itself. It's a service-level
instance of the same principle behind read replicas and read-only consoles for humans: fewer direct paths to the
primary.

### Read-only console
An investigation tool (e.g., a psql console) deliberately pointed at a read replica, enforced read-only, with a
short statement timeout — the standard safe pattern for letting a human actually look at production data without
giving them a raw credential to the writable primary. See [Read replica](#read-replica) and
[Statement timeout](#statement-timeout).

### Read/write-split proxy
An application- or infrastructure-level proxy that routes writes to a primary database and reads to a replica
automatically, often via environment-variable-detected endpoints. It's aimed more at services than at humans, but
rests on the same principle: no direct raw credential to the primary for anything that doesn't need to write.

### Runbook
A written, ideally scripted procedure for a specific operational task, designed so the privileged action it
encodes is correct and repeatable without requiring a human to freehand commands against production. It's what
lets "operate without standing access" actually work in practice — the runbook, not the engineer's memory, holds
the correct sequence.

### Scripted operation
A privileged action (a data fix, a config change) captured as a script that's reviewed once and then run through a
controlled path, rather than typed live against production. It converts a one-off risky manual action into a
reviewable, repeatable artifact.

### Support tooling (internal)
Purpose-built internal tools that let support or ops staff accomplish a task (look up a user, reset a flag)
without needing raw production access at all. It's the highest rung of "operating without standing access" —
removing the reason to touch prod in the first place, rather than making touching it safer. See
[L09](./lessons/L09-operating-without-standing-access.md).

---

## Failure Modes & Red Flags

### .env with production values
**RED FLAG.** A local `.env` file (or equivalent) on a developer's machine containing real production secrets —
database URLs, API keys — usually there because it was copied once for convenience and never removed. It means a
laptop compromise is a production compromise. See [secrets-management](../secrets-management/_index.md) for where
these values should live instead; this guide's concern is that they shouldn't be reachable from a personal machine
at all.

### Bolted-on session logging
**RED FLAG (anti-pattern).** Session logging added to a bastion after the fact via a wrapper script or shell
history capture, rather than built into the access path natively. It's fragile — easy to bypass, easy to forget
to maintain — which is exactly the gap identity-aware proxies (Teleport's native recording, Azure Bastion
Premium) are built to close.

### Direct SSH to prod
**RED FLAG.** An engineer's laptop able to `ssh` straight into a production host, with no broker, no short-lived
certificate, and no session recording in between. It's the single habit named most bluntly in this guide's source
teaching — "if you're SSH-ing straight into prod, it's a red flag" — because it collapses identity, network path,
and credential into one static, standing, unaudited hop. The fix is the whole access layer (see
[L04](./lessons/L04-the-access-layer.md)), not a stricter SSH key policy.

### Patching tax
The ongoing maintenance burden of keeping a bastion host patched, since it's a single high-value target that must
never fall behind. It's one of the "permanent tax" costs of the classic bastion pattern, alongside key rotation
and untested HA — a cost that doesn't exist in the same form once the bastion is replaced by a managed,
identity-aware proxy.

### Prod DB credentials on a laptop
**RED FLAG.** A production database connection string or password stored in a developer's local config, shell
history, or notes app. Named explicitly in this guide's source teaching as a red flag on its own terms — the
credential doesn't need to be misused maliciously to be a problem; it only needs the laptop to be lost, stolen, or
compromised.

### Undocumented workaround
The predictable result of any access control that's slower than the task it's blocking: engineers route around it
quietly, and the workaround is neither logged nor reviewed. It's the reason the migration sequence in
[L10](./lessons/L10-designing-the-regime.md) treats "arrives with a better way to work" as a requirement for
adoption, not a nice-to-have — a control that isn't adopted provides zero actual security regardless of how well
it's designed.

### Unmonitored break-glass account
**RED FLAG.** A break-glass account that exists but has no alerting wired to its use, or whose use is not
reviewed afterward. An unmonitored break-glass path is functionally a second, quieter standing-admin account —
it defeats the entire point of keeping it separate. See
[L06](./lessons/L06-jit-and-break-glass.md).

### Untested HA (bastion)
**RED FLAG.** A bastion host whose failover or high-availability setup has never actually been exercised, so
nobody knows whether losing it locks everyone out of production at the worst possible time. It's one of the
permanent costs the source teaching points at when it calls proper access-layer hardening "the thing you do once
and benefit from for years" — a bastion doesn't grant that benefit for free; it has to be kept working.
