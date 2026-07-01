# Generating and Consuming SBOMs: Knowing What Actually Shipped

> **When the next big vulnerability drops at 2am, the question is not "do we use that library somewhere?" — it is "can you prove it in minutes, not days?"**

**Tier:** Advanced  ·  **Lesson handle:** Generate an SBOM from a real build, trace why a chosen component is present, and write a short runbook for using the SBOM to answer "are we affected?" when an advisory drops — plus one sentence on why a build-time SBOM beats a manifest-derived one.

---

## Intuition

Think about the nutrition label on a packaged food product. Before nutrition labeling was mandated, if you wanted to know whether a particular sauce contained a known allergen, you had to contact the manufacturer, wait days for a reply, and hope they gave you an accurate ingredient breakdown. After labeling, the answer is right there on the package: every ingredient itemized, every quantity listed, printed at the time of manufacture and traveling with the product forever.

Now imagine that same product has a hundred sub-ingredients sourced from fifty suppliers, and each supplier's ingredient itself has sub-ingredients. The top-level label shows you "contains: tomatoes, onions, canola oil, natural flavors." What you actually need is a label that goes all the way down — the oil has a specific batch number, the "natural flavors" component resolves to a specific supplier and formulation, every sub-component is traceable. That is what a good nutrition label at industrial scale looks like: a machine-readable, end-to-end inventory of exactly what went into the jar you are about to ship.

A Software Bill of Materials is that label for software. It does not tell you whether any of those ingredients are dangerous. It tells you exactly what is in the jar. When a food safety alert drops — "batch X of canola oil is contaminated" — you pull your label, cross-reference, and know in seconds whether your product is affected and which SKUs to recall. Without the label, you are making phone calls and reading source manifests hoping you remembered everything.

That is the switch this lesson is trying to flip: from "we probably don't use that" to "the SBOM says definitively yes or no, and here is the version and the hash."

---

## What's actually happening

### What an SBOM is

An SBOM is a machine-readable inventory of every software component that makes up a delivered artifact. The key word is "inventory" — it describes contents, not behavior. A well-formed SBOM records, for each component:

- **Name and version**: the package identifier and its exact resolved version, not the range you declared.
- **Content hash**: a cryptographic digest of that component's contents, so you can detect if the bytes you are running differ from what was recorded.
- **Relationship to other components**: what depends on what. A flat list of packages misses the tree structure; a proper SBOM encodes that A depends on B which depends on C at a specific version.
- **License information**: the declared license for each component, which matters for both legal compliance and for understanding what you are distributing.
- **Origin metadata**: where the component came from — registry URL, source repository, supplier name if known.

Two formats dominate the ecosystem and are both worth understanding:

**CycloneDX** is designed around the use case of security analysis. It is compact and has native support for vulnerability data, services, formulas, and attestations. The JSON variant is widely supported by tooling and is straightforward to query programmatically. CycloneDX has a strong orientation toward what security teams actually need to do downstream — cross-reference with advisories, answer affected-or-not questions, attach attestations.

**SPDX** originated in the license-compliance world and was developed under the Linux Foundation. It has broader adoption in the open-source and government space, particularly in contexts where license obligations matter as much as security. SPDX also supports relationship encoding and component hashes; its expression language for licenses is especially rich. The U.S. government's SBOM guidance and several regulatory frameworks reference SPDX explicitly.

Both formats are standardized, well-supported by generation tooling, and capable of encoding the same underlying information. The practical choice between them usually comes down to your toolchain's defaults and what your consumers expect. Many teams generate both, which is easy since the underlying inventory is the same — only the serialization differs.

What the SBOM does not include is worth being equally explicit about.

### What an SBOM omits

An SBOM is an inventory, not an analysis. It does not:

- Tell you whether any component has a known vulnerability. That determination happens when you cross-reference the inventory against an advisory database. The SBOM is the input to that query; it is not the answer.
- Tell you whether a vulnerable code path is actually reachable in your application. Reachability is a separate analysis layered on top.
- Describe runtime behavior, network calls, or what the software does. It describes what it is made of.
- Guarantee the components are trustworthy. A component can appear in an SBOM with a correct hash and still be malicious if the malicious version was published to the registry before you pinned it.

This distinction matters because teams sometimes generate an SBOM, attach it to a release, and treat the act of generation as a security control. It is not. The SBOM is a precondition for fast, accurate security analysis — not a substitute for it. An inventory with no one querying it provides the same security posture as no inventory at all.

### Generating from the build versus from the manifest

This is the most important conceptual distinction in the lesson, and it is the one teams most often miss.

**Manifest-derived SBOM**: you take your `package.json`, `requirements.txt`, `go.mod`, `pom.xml`, or equivalent, and you generate an SBOM from it. This captures what you declared you depend on. It may capture version ranges rather than exact resolved versions. It misses transitive dependencies entirely unless your tool resolves the full tree — and even then, the resolution happens at generation time, which may not match the resolution that happened at build time. Manifest-derived SBOMs are easy to generate and are better than nothing, but they are not ground truth. They describe intent, not reality.

**Build-time SBOM**: you generate the SBOM as an output of an actual build process. The build has already resolved the dependency tree, downloaded exact versions, verified hashes, and assembled the artifact. The SBOM is produced from that resolved, assembled state. It captures:

- Exact versions of every transitive dependency, as actually resolved during this build.
- Vendored code that may not appear in any manifest — code copied in, generated files, embedded libraries.
- Components that enter through build plugins or code generators.
- The precise content hash of each component as it was used, not as it exists in a registry at some later date.

The gap between these two is where surprises live. A dependency confusion attack, for instance, works by substituting a different package than the one you intended — a manifest-derived SBOM might show the name you declared, while a build-time SBOM catches the actual package that was resolved. Vendored code that has been patched locally appears in the build-time SBOM but not in any manifest. A transitive dependency that silently upgraded between last week's build and today's build shows up in the build-time SBOM as a version change.

The trustworthy SBOM is always a build output. It is generated after the artifact is assembled, ideally as a side-effect of the same build step, and it is attached to the artifact — stored alongside it in an artifact registry, embedded in the container image, or cryptographically associated with the release artifact. An SBOM that lives in a separate repository and is updated manually by a human will drift from reality within weeks.

A useful mental model: the manifest is a recipe. The lockfile is a shopping list with specific SKUs. The build-time SBOM is a detailed label on the finished jar, printed by the factory at the moment of packaging. You want the jar's label, not the recipe.

### Consuming SBOMs from vendors and dependencies

SBOMs are not only something you generate — they are something you should ingest. When a major dependency or a vendor you rely on publishes an SBOM with their release, that document extends your own inventory. Their SBOM lists the components inside their package, which means when an advisory drops for a deep transitive dependency, you can trace the exposure not just through your own direct tree but through your vendors' trees as well.

Consuming a vendor SBOM means folding its component list into your affected-or-not analysis. Concretely: you have your own SBOM for your product. A vendor ships library X with their own SBOM listing what X is made of. When a CVE for component Y drops, you query both your own SBOM and the vendor's SBOM for Y. If either contains it, you are potentially affected.

This is the direction the ecosystem is moving: SBOMs as a standard handoff at every supplier boundary, so that by the time a question like "does any artifact in our whole environment use vulnerable component Y?" gets asked, the data exists to answer it programmatically across the entire graph.

In practice, today, vendor-provided SBOMs are inconsistent in quality and not universally available. But the valuable habit is to ingest them when they exist, store them, and build your querying tooling to work across a collection of SBOMs — yours and your suppliers' — rather than treating each as a standalone document.

### Operational use: the "are we affected?" query

The moment an advisory lands — a CVE is published, a security researcher posts, your tooling raises an alert — you enter a triage window. The first question is always: does this affect us? The second is: where, specifically?

Without an SBOM, answering this looks like: search the codebase for import statements, grep through lockfiles across multiple repositories, ask the team if anyone knows whether a particular dependency is used in any of the three services that were deployed last quarter. This process is slow, error-prone, and almost always incomplete. A team without good inventory often answers "we don't think so" when the correct answer is "yes, in the logging service, at version N-2."

With an SBOM, the query is programmatic. You search the SBOM for the affected package name. You filter by version range matching the advisory's affected versions. You look at which component in your own tree depends on it — the relationship graph tells you the path from your direct dependency down to the vulnerable transitive component. The answer is either "not present" with a record showing the search was performed, or "present at version X, introduced as a transitive dependency of Y, used in services A and B."

The operational runbook for this query is the artifact this lesson asks you to produce. It is a short, unambiguous checklist: given an advisory, what exact steps does your team take, in what order, using what tools and what SBOM files, to arrive at a confident affected/not-affected determination in under fifteen minutes? That runbook has real value. It means the answer to a 2am security alert is not "wake up the principal engineer" — it is "run the playbook."

---

## The workflow (copy this)

**Before you start:** you need a project that produces a build artifact — a compiled binary, a container image, a packaged library, or a deployed bundle. You also need an SBOM generation tool that fits your ecosystem. The specific tool varies by language and build system, but the conceptual steps below apply universally.

**Step 1: Generate the SBOM from the build, not the manifest.**

Run your SBOM generation tool as a step in your actual build process, after dependency resolution and artifact assembly have completed. The key constraint: the tool should be reading from the resolved, assembled state — the lockfile-verified installed packages, the vendor directory, the compiled output — not from the manifest alone.

For container images, generation typically works by scanning the image layers after the image is built. For language packages, generation works by scanning the installed dependency tree in the build environment. For compiled languages, it may involve reading build metadata or linking information.

Capture the output in both CycloneDX and SPDX formats if your tooling supports it easily. If not, pick the format your downstream tooling (advisory cross-reference, compliance reporting) expects.

**Step 2: Inspect the SBOM manually for the first few builds.**

Open the generated file and read it. Look for:
- The total component count. Is it higher or lower than you expected? A much lower count suggests the tool may have only captured direct dependencies. A much higher count is normal — transitive trees are deep.
- Whether the versions recorded match your lockfile exactly. Sample five or ten entries and cross-check.
- Whether any component is missing a version or a hash. These are gaps that limit your ability to query reliably later.
- Whether vendored or embedded code appears. If you have vendor directories or embedded assets, confirm they show up.

This manual inspection phase is not permanent overhead — it is a one-time calibration to trust your tooling.

**Step 3: Trace one component from the SBOM back to its origin.**

Pick a transitive dependency — something three levels deep in your tree, not a package you directly declared. Find it in the SBOM. Then answer: why is it present? Follow the relationship graph: what does your direct dependency need, and what does that need, until you arrive at the target component? This exercise proves that the SBOM's relationship data is populated and usable, and it builds the muscle for doing this quickly when an advisory names a component you have never heard of.

**Step 4: Attach the SBOM to the artifact.**

Store the SBOM file alongside the artifact it describes. For container images, this can mean storing the SBOM in your registry alongside the image, using a referrers API or a separate tag. For packaged releases, attach the SBOM to the release as a build artifact. For deployed services, store the SBOM in your artifact storage system with a reference from the deployment record. The governing principle: the SBOM and the artifact must stay together across the artifact's lifetime, including after it is in production. An SBOM that only lives in a build log is effectively inaccessible when you need it at 2am three months from now.

**Step 5: Write and test the "are we affected?" runbook.**

Before an advisory forces the question, write out the steps your team will follow. Then test it: find a past advisory for something your tree did or did not contain, run your runbook against your current SBOM, and verify you reach the correct answer. Time yourself. If the process takes more than fifteen minutes on a known case, the runbook needs refinement or the tooling needs improvement.

**Step 6: Wire the SBOM generation into CI.**

Once you trust the output, make it automatic. Every build that produces a release candidate or a production artifact should also produce and attach an SBOM. This should require no manual action. The SBOM should be version-correlated with the artifact — meaning you can take any deployed version identifier and retrieve the corresponding SBOM from storage.

---

## Produce the artifact

### Part A: Generated SBOM excerpt (annotated)

Below is a representative CycloneDX JSON structure showing the fields that matter most. Your real SBOM will have many more components and more metadata fields — this excerpt shows the skeleton you should expect and verify.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.5",
  "serialNumber": "urn:uuid:<build-generated-uuid>",
  "version": 1,
  "metadata": {
    "timestamp": "<ISO-8601 build timestamp>",
    "tools": [
      {
        "vendor": "<SBOM tool vendor>",
        "name": "<SBOM tool name>",
        "version": "<tool version>"
      }
    ],
    "component": {
      "type": "application",
      "name": "<your application name>",
      "version": "<your application version>"
    }
  },
  "components": [
    {
      "type": "library",
      "name": "<direct dependency name>",
      "version": "<exact resolved version — not a range>",
      "purl": "pkg:<ecosystem>/<name>@<version>",
      "hashes": [
        {
          "alg": "SHA-256",
          "content": "<hex digest of the component's contents>"
        }
      ],
      "licenses": [
        { "license": { "id": "<SPDX license identifier>" } }
      ],
      "scope": "required"
    },
    {
      "type": "library",
      "name": "<transitive dependency name>",
      "version": "<exact resolved version>",
      "purl": "pkg:<ecosystem>/<name>@<version>",
      "hashes": [
        {
          "alg": "SHA-256",
          "content": "<hex digest>"
        }
      ],
      "licenses": [
        { "license": { "id": "<SPDX license identifier>" } }
      ],
      "scope": "required"
    }
  ],
  "dependencies": [
    {
      "ref": "pkg:<ecosystem>/<your-app>@<version>",
      "dependsOn": [
        "pkg:<ecosystem>/<direct-dep>@<version>"
      ]
    },
    {
      "ref": "pkg:<ecosystem>/<direct-dep>@<version>",
      "dependsOn": [
        "pkg:<ecosystem>/<transitive-dep>@<version>"
      ]
    }
  ]
}
```

**What to verify in your real output:**
- Every `version` field is an exact resolved version, not a range.
- Every `hashes` array is populated with at least one hash.
- The `dependencies` section encodes the tree, not just a flat list.
- The `metadata.timestamp` reflects the actual build time.
- The `serialNumber` is unique per build (not copied from a template).

---

### Part B: "Are we affected?" runbook

```
RUNBOOK: Are we affected by advisory <ADVISORY-ID>?
================================================

TRIGGER: A CVE, GHSA, or internal advisory is published naming a specific
component (package name + affected version range).

GOAL: Reach a confident affected/not-affected determination with evidence
within 15 minutes of the advisory being received.

---

STEP 1 — Capture the advisory details
  - Package name (exact, including namespace/scope if applicable)
  - Affected version range (e.g., ">=1.2.0, <1.2.4")
  - Fixed version (if available)
  - Severity and CVSS score (for prioritization, not for yes/no)
  - Record: advisory ID, timestamp, responder name

STEP 2 — Identify the artifacts in scope
  - List every production artifact currently deployed or recently released.
  - For each artifact, retrieve its corresponding SBOM from artifact storage.
    (If no SBOM exists for a deployed artifact, escalate immediately —
    this is a gap in your inventory, and you cannot answer the question
    without it. See the gap-response section below.)

STEP 3 — Query each SBOM for the affected package
  - Search each SBOM's component list for the exact package name.
  - For every match, check whether the recorded version falls within
    the advisory's affected version range.
  - Record: package name, version found (or "not present"), artifact name.

STEP 4 — Trace the dependency path (if present)
  - For any match: use the SBOM's dependency graph to trace the path
    from the vulnerable component back to the direct dependency that
    introduced it.
  - Record: the full dependency path (e.g., your-app -> lib-A -> lib-B -> vulnerable-pkg).
  - This determines whether the vulnerable code path is even reachable
    and tells you which direct dependency controls the upgrade.

STEP 5 — Determine affected services and severity
  - Map each affected artifact to the production services or environments
    that run it.
  - Combine SBOM evidence (version present) with deployment records
    (where that artifact is running).
  - Record: list of affected services with artifact version and deployment date.

STEP 6 — Produce a written determination
  - Write a one-paragraph summary:
    "Advisory <ID> names <package> at versions <range>. Our SBOM for
    <artifact> at version <N> shows <package> at version <V>, which
    [is / is not] in the affected range. It is introduced as a
    transitive dependency of <direct-dep>. Affected services: [list].
    Not-affected artifacts: [list with evidence]."
  - Attach the SBOM query output as evidence.

STEP 7 — Escalate or remediate
  - If affected: create a ticket with severity matching the advisory,
    referencing the dependency path. Assign remediation (typically:
    upgrade the direct dependency that controls the vulnerable transitive).
  - If not affected: record the determination with evidence and close.
    Retain the record — you may need to demonstrate diligence later.

---

GAP RESPONSE (no SBOM for a deployed artifact):
  - Fall back to lockfile inspection for that artifact's version.
  - Document that this determination is lockfile-derived, not SBOM-verified.
  - Treat the answer as lower-confidence and flag for re-verification.
  - Prioritize generating SBOMs for all production artifacts going forward.

---

WHY BUILD-TIME SBOM BEATS MANIFEST-DERIVED:
  A manifest-derived SBOM reflects what you declared you wanted; a
  build-time SBOM reflects what actually assembled and shipped, including
  exact resolved transitive versions, vendored code, and build-tool
  contributions — the gap between them is exactly where a supply-chain
  compromise or silent version drift hides.
```

---

## Pitfalls

**Pitfall 1: Generating an SBOM and never querying it (the checkbox trap)**

The tell: your organization has a policy that requires an SBOM for every release. SBOMs are generated, attached to artifacts, and stored. The last time anyone opened one was to verify the generation step was working. When an advisory drops, the response process does not mention the SBOM — teams grep lockfiles and ask Slack.

Fix: the SBOM is only valuable as a query target. Write the "are we affected?" runbook before the first real advisory forces the question, and actually run it against past advisories to verify it works. If no one in the organization knows how to query the SBOM, the generation step is theater.

---

**Pitfall 2: Trusting a manifest-derived SBOM as ground truth**

The tell: your SBOM generation runs against the manifest or a statically-analyzed dependency graph rather than a real build. The team refers to it as the source of truth for what is deployed. Nobody has checked whether the resolved transitive tree at build time matches what the SBOM says.

Fix: generate from the build, not the manifest. If your current tooling only supports manifest-derived generation, treat its output as a starting approximation and label it accordingly. Add a build step that generates from the installed, resolved package tree. Spot-check the results against the lockfile and against the actual installed versions in the build environment.

---

**Pitfall 3: No SBOM retention — you can't answer retroactively**

The tell: SBOMs are generated per build but stored only as ephemeral build artifacts that are cleaned up after thirty days. A vulnerability is discovered in a component that was in production for a long time. The question "was version X of our service affected?" cannot be answered because the SBOM for version X was deleted.

Fix: SBOM retention should follow artifact retention policy, not build log retention policy. If you keep a production artifact for eighteen months, keep its corresponding SBOM for at least as long. Store SBOMs in your artifact registry or a dedicated document store with version-correlated identifiers, not in build logs.

---

**Pitfall 4: Not attaching the SBOM to the artifact**

The tell: SBOMs are stored in a wiki, a documentation repo, or a shared drive — not linked to specific artifact versions. When you need the SBOM for a specific deployed version, you have to find the right build date, search through a folder, and hope the naming convention is consistent enough to identify the correct file.

Fix: the SBOM must be retrievable by artifact identifier. Store it in the same system as the artifact, with the same version identifier. For container images, use the referrers API or a conventional side-tag. For packaged releases, attach the SBOM file to the release alongside the main artifact. The test: given a running artifact's version string, can you retrieve its SBOM in under one minute without asking a human?

---

**Pitfall 5: Assuming an SBOM equals a vulnerability scan**

The tell: a team generates an SBOM and concludes they have "done the security work" for the release. The SBOM appears in release checklists as a security control alongside static analysis and dependency auditing, as if they are equivalent.

Fix: clarify the distinction explicitly in your team's documentation and onboarding. An SBOM is an inventory. A vulnerability scan is a cross-reference of that inventory against advisory databases. Both are necessary and neither replaces the other. An SBOM without advisory cross-referencing is like a nutrition label without a dietary guideline to compare it against — useful data, but no decision yet.

---

**Pitfall 6: Incomplete SBOM coverage — vendored and embedded components are missing**

The tell: your SBOM component count is suspiciously low. You have a vendor directory with pinned copies of several libraries, and a few statically-linked assets. None of them appear in the SBOM. When a vulnerability is disclosed in one of the vendored libraries, querying the SBOM returns "not found" even though the code is present.

Fix: configure your SBOM generation tool to scan vendor directories, embedded assets, and static link outputs — not only the package manager's recorded dependencies. After the first generation, manually cross-check the component count against what you know is in the codebase. If vendored code is missing, the tool is running against the wrong input.

---

## Terms used

- **SBOM (Software Bill of Materials)**: A machine-readable inventory of every component in a software artifact — names, versions, hashes, relationships, and license information. Not a vulnerability report; a component catalog.

- **CycloneDX**: An SBOM standard designed for security analysis use cases. Supports components, services, vulnerability annotations, formulas, and attestations. Commonly serialized as JSON.

- **SPDX**: An SBOM standard originating in the license-compliance domain, developed under the Linux Foundation. Has a rich license expression language and is widely referenced in government and open-source contexts.

- **Component inventory**: The list of software components — direct and transitive — that make up a delivered artifact, along with their metadata.

- **Build-time SBOM**: An SBOM generated as an output of an actual build process, from the resolved, assembled artifact state. Captures exact resolved versions, transitive dependencies, vendored code, and build-tool contributions.

- **Manifest-derived SBOM**: An SBOM generated from the project manifest (e.g., package.json, requirements.txt) rather than from an actual build. Reflects declared intent, not what actually assembled and shipped.

- **Transitive dependency**: A package your code does not directly import but that is pulled in because one of your direct dependencies requires it. Often the majority of the dependency tree.

- **Dependency tree**: The full graph of direct and transitive dependencies, showing which package depends on which at what version.

- **Integrity hash**: A cryptographic digest of a package's contents. The SBOM records this so you can verify that the bytes running in production match what was recorded at build time.

- **CVE**: Common Vulnerabilities and Exposures — the standard identifier system for publicly disclosed security vulnerabilities. A CVE number is the canonical way to reference a specific vulnerability across tooling and advisory databases.

- **GHSA**: GitHub Security Advisory — GitHub's advisory database identifier, often issued alongside or before a CVE is assigned.

- **Severity**: A qualitative or quantitative rating (critical, high, medium, low) of a vulnerability's potential impact, typically encoded as a CVSS score. Used for triage prioritization, not for yes/no affected determination.

- **Reachability**: Whether a vulnerable code path within a component is actually invoked by your application. A component may be present but the vulnerable function may never be called, reducing effective risk.

- **Triage**: The process of evaluating a security finding — confirmed real, false positive, severity accurate, reachable, already mitigated — to decide what action to take and with what urgency.

- **Provenance**: A verifiable record of where an artifact came from — what source code, what build system, what build parameters produced it. An SBOM records what is in an artifact; provenance records how it was made. These are complementary and rung 8 covers provenance in depth.

- **Attestation**: A signed statement about a software artifact — for example, "this SBOM was generated by this tool from this build." Attestations are how you make SBOM claims verifiable rather than just asserted.

- **PURL (Package URL)**: A standardized URL scheme for identifying software packages unambiguously across ecosystems. CycloneDX uses PURLs as component identifiers, enabling tooling to query advisory databases using the same identifier the SBOM uses.

- **Incident response runbook**: A written, step-by-step procedure for responding to a specific type of security event. The "are we affected?" runbook in this lesson is a targeted form of incident response runbook.

---

## Going deeper

**Read:**

The NTIA (U.S. National Telecommunications and Information Administration) published a series of documents on SBOM minimum elements, framing, and use cases. These documents are freely available and give the policy and operational context that underlies why SBOMs are becoming required in regulated industries and government procurement. Reading the minimum-elements document gives you a precise vocabulary for what a conformant SBOM must contain.

The CycloneDX specification documentation describes every field, relationship type, and extension point. Reading it alongside a real generated SBOM helps you understand which fields are populated by your tooling and which are left empty — those gaps are where your tool may be giving you incomplete data.

**Practice:**

Take a project you own — even a small one — and generate a build-time SBOM from it. Then deliberately search for a component you know is in the transitive tree. See how deep the dependency graph goes. Try to answer "where does this come from, and which of my direct dependencies introduced it?" using only the SBOM's relationship data.

Then find a past advisory (any CVE from the last year for a commonly-used library) and run your "are we affected?" runbook against your generated SBOM. Time the process. If it takes more than ten minutes for a single project, investigate where the bottleneck is — retrieval, tooling, or the runbook's clarity.

If you have a vendor or open-source dependency that ships an SBOM with their releases, download it and add a step to your runbook that folds it into the query. The habit of treating vendor SBOMs as consumable inputs, not just acknowledgments, is what turns the SBOM ecosystem into a collective defense.

**Bridge to Rung 8 — Provenance, Signing, and Verification:**

The SBOM answers "what is in this artifact?" But it does not answer "how do I know this SBOM was produced by my build system and not substituted by an attacker?" A well-formed SBOM attached to a release is a document that can be tampered with just like any other file. Rung 8 introduces the mechanisms — signed provenance, keyless signing via short-lived credentials, and transparency logs — that let you cryptographically prove the SBOM's own origin and integrity. The progression is deliberate: first you learn to produce an accurate inventory, then you learn to make that inventory unforgeable.
