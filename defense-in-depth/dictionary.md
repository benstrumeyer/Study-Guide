# Defense in Depth — Dictionary

**Defense in depth** — A security strategy that layers multiple independent controls across a system so that the failure or bypass of any single control does not lead to a full compromise. Named by analogy to military defense in depth, where each layer buys coverage and time the layer before it didn't have.

**Trust boundary** — The exact point where a request or piece of data crosses from one zone of trust into another (e.g., client to server, internet to internal network, service to service) and where authentication, authorization, and validation must be re-enforced, not assumed.

**Single point of trust / single point of failure** — A single control, component, or credential whose failure or bypass is sufficient, on its own, to compromise the whole system. Defense in depth exists specifically to eliminate reliance on any one of these.

**Structural control** — A control that makes a class of failure impossible by construction (e.g., parameterized queries eliminating SQL injection, a type system preventing a category of bug), rather than merely limiting damage after something goes wrong.

**Compensating control** — A control that doesn't prevent a failure but limits or detects the damage after the fact (e.g., rate limiting, anomaly alerting, encryption at rest). Useful, but not a substitute for fixing the root cause.

**Blast radius** — The set of resources, data, or systems an attacker can reach once a single credential, service, or container is compromised. A core design question is how small this can be made for any one compromise.

**Least privilege** — The principle that every user, service, and credential should hold only the minimum permissions needed to do its job and nothing more, so a compromise of it grants the smallest possible blast radius.

**Zero trust** — An architecture philosophy that assumes no request is implicitly trusted based on network location (e.g., "inside the corporate network"), and instead re-authenticates and re-authorizes every request at every boundary, treating internal traffic the same as external.

**Attack surface** — The complete set of points (endpoints, inputs, dependencies, interfaces, pipelines) through which an attacker could attempt to interact with or compromise a system. Reducing it means removing unnecessary exposure.

**Supply chain attack** — An attack that compromises a system indirectly, through its dependencies, build tooling, or CI/CD pipeline, rather than attacking the application code directly (e.g., a poisoned npm package or a compromised build server).

**SBOM (software bill of materials)** — A machine-readable inventory of every component, library, and dependency (with versions) that goes into a piece of software, used to quickly identify exposure when a vulnerability is disclosed in one of them.

**Assume breach** — An operating posture that plans as if an attacker has already gotten past at least one layer, shifting investment toward detection, containment, and response rather than relying solely on prevention.

**Residual risk** — The risk that remains after all planned controls have been applied. No set of layers reduces risk to zero, so residual risk must be explicitly acknowledged and consciously accepted, not ignored.

**Network segmentation** — Dividing a network into isolated zones (subnets, VPCs, security groups) so that compromising one segment doesn't automatically grant access to every other segment.

**Perimeter security** — Controls placed at the outer edge of a system (TLS termination, WAF, CDN, rate limiting) that filter and gate traffic before it reaches internal services. The first gate a request faces, never the only one.

**Artifact provenance / signing** — Cryptographically verifying that a build artifact (container image, package, binary) was produced by a known, trusted pipeline and hasn't been tampered with since, so a compromised build step or storage location can be detected.

**Rate limiting** — Restricting how many requests a client can make in a given time window, used to blunt brute-force attempts, credential stuffing, and abuse without necessarily blocking legitimate traffic outright.

**Workload identity** — An identity assigned to a running service or process itself, rather than a long-lived shared secret, so it can authenticate to other services and be scoped with least-privilege permissions tied to that specific workload.

**Canary token** — A deliberately planted fake credential, file, or endpoint that has no legitimate use, so any access to it is a high-confidence signal that an attacker is present.

**Dependency confusion / typosquatting** — Supply-chain attack techniques where an attacker publishes a malicious package with a name matching (dependency confusion: an internal package name published publicly at a higher version) or closely resembling (typosquatting: a near-identical name to a popular package) a legitimate dependency, tricking a build into pulling the malicious one.
