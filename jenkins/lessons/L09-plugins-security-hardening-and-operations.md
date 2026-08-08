# Plugins, Security Hardening, and Day-2 Operations
> **An unmanaged Jenkins is a ticking clock**: lock down auth, prune the plugin surface, codify config, and prove you can recover before you need to.

**Tier:** Expert  ·  **Lesson handle:** Harden an instance: lock down authorization to a least-privilege matrix/role model, audit and prune the installed plugins while pinning versions, capture the whole configuration in JCasC so the instance can be rebuilt from code, and produce a backup/restore runbook plus a one-page threat model of the controller and agents.

---

## Intuition

Imagine a city that starts as a small town. In the early days everyone knows everyone, the sheriff trusts every visitor, and the infrastructure works fine because there are only a dozen buildings. Then the town grows into a city — thousands of residents, hundreds of contractors coming and going, supply trucks from dozens of vendors — and nobody ever updated the security model. The gates are still open. The blueprints for city hall exist only in the sheriff's head. The water plant has no backup generator.

Jenkins follows exactly this arc in most organizations. It starts as someone's laptop experiment, grows into the team's build server, and eventually becomes the beating heart of every deployment the company makes — all while running the same trust model that made sense on day one. The single admin account whose password lives in a sticky note. The 140 plugins nobody audited in three years. The JENKINS_HOME directory that has never been backed up outside the server it lives on.

Day-2 operations is the discipline of treating Jenkins like the critical infrastructure it has become. That means three interlocking practices:

1. **Harden the surface** — limit who can do what, limit what code can run, and limit how much damage a compromised agent can do to the controller.
2. **Contain the plugin risk** — treat plugins as a supply chain, not a free lunch. Every plugin is code running inside the Jenkins JVM with access to JENKINS_HOME.
3. **Codify and prove recovery** — if you cannot rebuild the instance from source control in under an hour, you have not achieved operational maturity. JCasC and a tested backup runbook are how you prove it.

The mental model is a **three-layer security onion**: the outermost layer is authentication (who are you?), the middle layer is authorization (what are you allowed to do?), and the innermost layer is execution isolation (what can your code actually touch?). Each layer must hold independently, because failures compound when they stack.

---

## What's Actually Happening

### Authentication: Proving Identity

Jenkins ships with its own internal user database, which is fine for experiments but wrong for any shared instance. The real options are:

**LDAP / Active Directory** — Jenkins connects to your organization's directory, delegates the password check, and imports group membership. Users log in with their corporate credentials. Groups map to Jenkins roles. When someone leaves the company and their AD account is disabled, they lose Jenkins access automatically — no manual cleanup required.

**SAML 2.0 / OIDC (SSO)** — modern organizations run an identity provider (Okta, Azure AD, Google Workspace, Keycloak) that supports SAML or OpenID Connect. Jenkins acts as the service provider, redirecting unauthenticated users to the IdP login page. After a successful login the IdP sends a signed assertion back to Jenkins. This means multi-factor authentication, session policies, and access reviews all live in the IdP — Jenkins just trusts signed tokens. The OWASP SSO plugin or the Keycloak plugin provide these flows.

**API tokens** — human users authenticate interactively via the browser, but scripts, CLIs, and other services must use API tokens, not passwords. API tokens are per-user, revokable, and should be rotated on a schedule. Never embed a username+password in a script.

**Anonymous access** — the default Jenkins configuration allows unauthenticated users to read job output. This is almost always wrong in a corporate or internet-facing instance. The first hardening step is: **disable anonymous access**. Set "Security Realm" and then set "Authorization" to something stricter than "Anyone can do anything."

### Authorization: Controlling What Each Identity Can Do

Jenkins has several built-in authorization strategies:

**Matrix-based security** — a grid where rows are users/groups and columns are permissions. The permissions are granular: Overall/Read, Job/Build, Job/Configure, Job/Delete, Credentials/Create, Agent/Connect, and so on. You grant each combination explicitly. This is the most auditable model: you can read the entire access control list from one screen.

| | Overall/Read | Job/Build | Job/Configure | Credentials/Create |
|---|---|---|---|---|
| developer | ✓ | ✓ | | |
| release-manager | ✓ | ✓ | ✓ | |
| readonly | ✓ | | | |

*A matrix-security grid — rows are users/groups, columns are permission bits, a checked cell is a grant.*

**Role-based authorization strategy (RBAC)** — provided by the Role Strategy plugin. You define named roles (e.g., `developer`, `release-manager`, `readonly`) with permission sets, then assign users or groups to roles, optionally scoped to a folder or job name pattern. This scales better than matrix when you have many teams sharing one controller.

**Folder-based access** — the Folders plugin lets you nest jobs inside folders and assign permissions at the folder level. A team owns their folder; they cannot see or touch other teams' folders. This is the standard multi-tenant layout on a shared Jenkins controller.

**Least-privilege principle** — the guiding rule is: grant the minimum permission that lets the person do their job. A developer who only triggers builds does not need Job/Configure. A readonly dashboard user needs Overall/Read and Job/Read, nothing more. An agent connection account needs Agent/Connect and Agent/Disconnect, nothing else.

### Script Security and the Groovy Sandbox

Pipeline code runs as Groovy on the controller. Without guardrails, any developer who can write a Jenkinsfile can execute arbitrary code on the controller JVM — reading files, exfiltrating credentials, or modifying system state.

The **Script Security plugin** interposes a sandbox. In sandbox mode, Groovy calls are checked against a whitelist of approved methods before execution. A call to `Runtime.getRuntime().exec("rm -rf /")` is blocked because `Runtime.exec` is not on the whitelist. When a pipeline needs a call that is not whitelisted, a Jenkins administrator sees a pending approval request in **Manage Jenkins → In-process Script Approval**. The admin reviews the specific call signature and approves or denies it.

The failure mode is **over-approving**. Admins get tired of approval requests and start clicking "Approve" without reading what they are approving. The correct discipline is: if a pipeline needs a risky call, move the logic into a shared library (which runs outside the sandbox with explicit admin trust), not inline in the Jenkinsfile.

Declarative pipelines run mostly inside the sandbox. Scripted pipelines (`node { ... }` blocks) can optionally run outside the sandbox if an admin has approved the full script — this is what happens when you paste a script into the "Script Console" with admin privileges, which is a significant capability.

### Agent-to-Controller Isolation

In L04 you learned that agents execute builds and the controller orchestrates. The security implication is that agents must not be able to control the controller. Jenkins enforces this through the **Agent-to-Controller Security** subsystem (also called the "remoting channel access control"):

- Agents can read and write files inside their own workspace.
- Agents cannot read or write arbitrary files on the controller's filesystem.
- Agents cannot invoke arbitrary Java code on the controller.
- Agents can call only a defined set of controller-side operations through the remoting channel.

The access control rules are configured in **Manage Jenkins → Security → Agent → Controller Security**. When you see a build fail with "Agent is not allowed to read file X on the controller", that is this subsystem doing its job. The fix is almost never to disable the subsystem; it is to restructure the pipeline so the file operation happens on the agent or via an approved artifact transfer.

Additional agent hygiene:

- **Run agents as a dedicated low-privilege OS user**, not root and not the same user as the controller.
- **Isolate build environments** — use Docker agents so each build gets a fresh container. The container is destroyed after the build, eliminating cross-build contamination.
- **Rotate agent secrets** — each agent connects with a JNLP secret. If an agent machine is decommissioned or suspected compromised, delete the agent in Jenkins and recreate it so the old secret is invalid.
- **Label agents semantically, not by hostname** — a label like `linux-docker` survives when you replace machines; a label like `build-server-03` does not.

### The Plugin Ecosystem as a Supply Chain

Every Jenkins plugin is a JAR that runs inside the Jenkins JVM. A plugin with a CVE is remote code execution potential inside your build infrastructure. The attack surface grows linearly with the number of installed plugins.

**Plugin update discipline:**

1. Update plugins on a **scheduled cadence** (weekly or biweekly), not ad hoc.
2. Test plugin updates on a **staging Jenkins** before applying to production. A bad plugin update that breaks pipelines at 3 PM on a Thursday is an outage.
3. Read the changelog before updating. Many plugin updates contain breaking API changes that silently change pipeline behavior.
4. Subscribe to the Jenkins security advisories mailing list. When a critical CVE drops, you need to know the same day.

**Plugin pinning and version locking:**

Jenkins stores plugin versions in `JENKINS_HOME/plugins/`. Each plugin is a `.jpl` or `.hpi` file. You can pin a specific version by managing plugins through JCasC (covered below) or by maintaining a `plugins.txt` manifest in your configuration repository that lists `plugin-name:version` pairs. The Jenkins Docker official image supports installing from such a manifest at startup with `jenkins-plugin-cli`.

**Plugin audit — the pruning exercise:**

Navigate to **Manage Jenkins → Manage Plugins → Installed**. Sort by last update date. For each plugin, ask:
- Does any current pipeline use this plugin's steps or functions? (Search your Jenkinsfile corpus.)
- Is this plugin still actively maintained upstream?
- Does it have open unpatched CVEs?

Unused plugins with open CVEs should be uninstalled. Unused plugins with no CVEs are still risk surface — prune them. The goal is a minimal, intentional plugin set.

**The "too many plugins" anti-pattern** — it is common to find Jenkins instances with over a hundred plugins, most installed years ago by someone trying something and forgetting to clean up. Each of those plugins is a dependency graph of its own. Reducing plugin count is one of the highest-leverage security actions available to an operator.

### JCasC — Configuration as Code

Jenkins Configuration as Code (JCasC) is a plugin that lets you describe the entire Jenkins system configuration in a YAML file. Instead of clicking through the UI to configure LDAP, define roles, set the number of executors, or configure the Git plugin, you write YAML and Jenkins reads it on startup (or on demand).

A JCasC file is the **recipe for your Jenkins instance**. Committed to source control, it means:
- A new Jenkins instance can be configured from scratch by applying one YAML file.
- All configuration changes are reviewed as pull requests, not silent UI clicks.
- Configuration drift is detectable: if someone hand-edits the UI and pushes a change, the JCasC file in Git tells you what the intended state was.

JCasC lives at `JENKINS_HOME/jenkins.yaml` by default, or at a path you specify in the environment variable `CASC_JENKINS_CONFIG`. You can also point it at a URL, which enables fetching config from a secure config store at startup.

The JCasC plugin ships an **Export** button under **Manage Jenkins → Configuration as Code → View Configuration**. This exports the current live configuration as YAML. The workflow for bootstrapping JCasC on an existing instance is: export the current config, commit it, then treat that YAML as the source of truth going forward.

### Backup, Restore, and Disaster Recovery

JENKINS_HOME is the single source of truth for everything Jenkins knows: job definitions (if not in Jenkinsfile/SCM), build history, credentials, plugin configuration, user accounts, and node configurations. Losing JENKINS_HOME without a backup is losing everything.

**What to back up:**

| Path | What it contains | Priority |
|---|---|---|
| `JENKINS_HOME/jobs/` | Job configs and build history | High |
| `JENKINS_HOME/users/` | Local user accounts and API tokens | High |
| `JENKINS_HOME/secrets/` | Master encryption key and credentials | Critical |
| `JENKINS_HOME/credentials.xml` | Encrypted credential store | Critical |
| `JENKINS_HOME/config.xml` | Global Jenkins config | High |
| `JENKINS_HOME/plugins/` | Installed plugin JARs | Medium (reproducible from manifest) |
| `JENKINS_HOME/nodes/` | Agent configurations | Medium |
| `JENKINS_HOME/logs/` | Audit logs | Low (don't need for restore) |

The `secrets/` directory contains the master key that Jenkins uses to encrypt credentials. **Without it, credentials.xml is unreadable garbage.** Backup secrets/ with the same care as a private key. Store it encrypted at rest (not in the same bucket as the rest of the backup, in a best-practice setup).

**Backup strategies:**

- **Filesystem snapshot** — take a periodic snapshot of the JENKINS_HOME volume (EBS snapshot, LVM snapshot, ZFS snapshot). Fast, complete, point-in-time. The downside is you must quiesce or tolerate in-flight build state.
- **Thin Backup plugin** — a Jenkins plugin that creates scheduled ZIP backups of JENKINS_HOME, with configurable exclusions (e.g., skip workspace/ and logs/ to keep backups small). Stores backups to a configurable local directory; pair with an S3 sync job.
- **SCM-backed jobs** — if all your jobs are Jenkinsfile-in-repo (which they should be after L02), you lose nothing when JENKINS_HOME is destroyed except build history. Build history is often acceptable to lose. Job configuration is not a concern because it lives in Git.

**The restore runbook — minimum viable steps:**

1. Provision a new server or container with the same Jenkins version.
2. Restore `secrets/` first, before anything else.
3. Restore `config.xml`, `credentials.xml`, `users/`, `nodes/`.
4. Install plugins from the pinned manifest (or restore `plugins/` from backup).
5. Apply JCasC YAML to restore system configuration.
6. Restore `jobs/` (or re-scan SCM organizations to rediscover Jenkinsfile-backed jobs).
7. Reconnect agents.
8. Run a canary build to confirm the instance is healthy.

**Recovery time objective (RTO)** — the target for how fast you can restore. For a JCasC-managed, SCM-backed Jenkins instance, the RTO should be under one hour. If it takes longer, your process is manual where it should be automated.

**Recovery point objective (RPO)** — the target for how much data you can afford to lose. Daily snapshots give you up to 24 hours of lost build history. For most teams, that is acceptable. For compliance-sensitive environments, hourly snapshots or continuous streaming backup (e.g., to S3) may be required.

---

## The Workflow (Copy This)

This is a structured hardening sprint. Work through it in order; each step builds on the previous.

**Step 1 — Disable anonymous access**
1. Go to **Manage Jenkins → Security → Security Realm**. Set it to your LDAP/OIDC provider (or the Jenkins internal database for a lab). Never leave it as "None".
2. Go to **Authorization**. Set it to "Matrix-based security" or "Role-Based Strategy". Set the anonymous user row to have zero permissions.
3. Verify: open an incognito browser window and confirm you are redirected to a login page, not shown the dashboard.

**Step 2 — Build a least-privilege access matrix**
1. List every human role that interacts with Jenkins: developer, team lead, release manager, ops/SRE, readonly auditor, CI service account.
2. For each role, list the minimum permissions they need. Use the Jenkins permission documentation to understand each permission's scope.
3. If using Role Strategy: create named roles and assign users or LDAP groups to them. If using matrix security: add each LDAP group as a row and check only the boxes that role needs.
4. Verify: log in as a test user in each role and confirm they can do what they should and cannot do what they should not.

**Step 3 — Audit and prune plugins**
1. Export the installed plugin list: `jenkins-cli list-plugins > plugins-installed.txt` (using the Jenkins CLI — see L01 for setup).
2. For each plugin, check the Jenkins plugin advisory page for CVEs.
3. For each plugin, grep your Jenkinsfile corpus: `grep -r "pluginName" .` — if nothing uses it, mark it for removal.
4. Uninstall unused plugins via **Manage Plugins → Installed → Uninstall**.
5. Update remaining plugins via **Manage Plugins → Updates → Update All**.
6. Restart Jenkins and run a canary build.
7. Record the final list as your pinned manifest.

**Step 4 — Enable and configure Script Security**
1. Confirm the Script Security plugin is installed (it ships with most Jenkins distributions).
2. Go to **Manage Jenkins → In-process Script Approval**. Review any pending approvals. Approve only what you can justify; reject anything you cannot explain.
3. Audit existing approved scripts. Remove approvals for scripts no longer in use.
4. Set a policy: script approvals require a second pair of eyes (two-person rule).

**Step 5 — Verify Agent-to-Controller security**
1. Go to **Manage Jenkins → Security → Agent → Controller Security**. Confirm it is enabled.
2. Review any custom rules. Rules that relax access ("allow agents to read X on controller") should be documented with a justification.
3. Confirm agents run as low-privilege OS users. SSH into an agent and run `whoami` — it should not be `root`.

**Step 6 — Bootstrap JCasC**
1. Install the "Configuration as Code" plugin.
2. Go to **Manage Jenkins → Configuration as Code → View Configuration** and export the current config.
3. Edit the exported YAML to remove machine-specific noise (e.g., absolute paths, local temp credentials).
4. Commit the YAML to a configuration Git repository (separate from your application code).
5. Set `CASC_JENKINS_CONFIG` to point at the YAML file path or URL.
6. Restart Jenkins and confirm it reads the YAML without errors (check the system log).
7. Make a test change via the YAML (e.g., change the system message), push it, reload config via **Manage Jenkins → Configuration as Code → Reload Existing Configuration**, and verify the UI reflects the change.
8. Write a CI pipeline that validates the YAML against the JCasC schema on every pull request.

**Step 7 — Implement and test backup/restore**
1. Choose a backup mechanism (Thin Backup plugin or filesystem snapshot).
2. Configure it to run nightly, retaining at least 7 days of backups.
3. Configure the backup destination to be off-machine (S3, NFS, object storage).
4. **Test the restore** — this step is skipped more often than any other, and it is the most important. Spin up a second Jenkins instance, restore the backup, and verify a build completes successfully.
5. Document the restore procedure as a runbook. Include the exact commands.
6. Schedule a quarterly restore drill.

**Step 8 — Write the one-page threat model**
1. Draw the controller and its agents, the SCM system, the artifact store, and the secret store.
2. For each connection, ask: what can an attacker who controls one end of this connection do to the other?
3. For each component, ask: what happens if this is compromised?
4. List the top five risks by likelihood × impact.
5. For each risk, list the control already in place and the residual risk.
6. Review the threat model with your team and update it after any major infrastructure change.

---

## Produce the Artifact

### JCasC skeleton (save as `jenkins.yaml` in your config repo)

```yaml
# jenkins.yaml — JCasC configuration for the ACME Jenkins instance
# Source of truth: git@github.com/acme/jenkins-config.git
# Apply: Manage Jenkins → Configuration as Code → Reload Existing Configuration

jenkins:
  systemMessage: "ACME CI — managed by JCasC. Manual changes will be overwritten."
  numExecutors: 0          # No builds on the controller; use agents only
  mode: EXCLUSIVE
  quietPeriod: 5

  securityRealm:
    ldap:
      configurations:
        - server: "ldaps://ldap.acme.internal:636"
          rootDN: "dc=acme,dc=internal"
          userSearchBase: "ou=people"
          userSearch: "uid={0}"
          groupSearchBase: "ou=groups"
          managerDN: "${LDAP_MANAGER_DN}"    # injected from environment
          managerPasswordSecret: "${LDAP_MANAGER_PASSWORD}"

  authorizationStrategy:
    roleBased:
      roles:
        global:
          - name: "admin"
            description: "Full access — on-call SRE only"
            permissions:
              - "Overall/Administer"
            assignments:
              - "cn=jenkins-admins,ou=groups,dc=acme,dc=internal"
          - name: "developer"
            description: "Build, read logs, cancel own builds"
            permissions:
              - "Overall/Read"
              - "Job/Build"
              - "Job/Cancel"
              - "Job/Read"
              - "View/Read"
            assignments:
              - "cn=engineers,ou=groups,dc=acme,dc=internal"
          - name: "readonly"
            description: "Dashboard and log access for stakeholders"
            permissions:
              - "Overall/Read"
              - "Job/Read"
              - "View/Read"
            assignments:
              - "cn=product-managers,ou=groups,dc=acme,dc=internal"

  nodes:
    - permanent:
        name: "linux-docker-01"
        labelString: "linux docker"
        numExecutors: 4
        remoteFS: "/home/jenkins/agent"
        launcher:
          jnlp:
            workDirSettings:
              disabled: false

  globalNodeProperties:
    - envVars:
        env:
          - key: "ORG_NAME"
            value: "acme"

credentials:
  system:
    domainCredentials:
      - credentials:
          - usernamePassword:
              id: "github-app-credentials"
              description: "GitHub App for SCM checkout"
              username: "${GITHUB_APP_ID}"
              password: "${GITHUB_APP_PRIVATE_KEY}"
              scope: GLOBAL

unclassified:
  location:
    url: "https://jenkins.acme.internal/"
    adminAddress: "ci-alerts@acme.internal"
  gitHubPluginConfig:
    hookUrl: "https://jenkins.acme.internal/github-webhook/"

tool:
  git:
    installations:
      - name: "Default"
        home: "git"
```

### Plugin pinned manifest (save as `plugins.txt` in your config repo)

```
# plugins.txt — pinned plugin list for ACME Jenkins
# Install with: jenkins-plugin-cli --plugin-file plugins.txt
# Update by: bumping versions here, testing on staging, then promoting to prod

# Core workflow
workflow-aggregator:latest
pipeline-stage-view:latest
blueocean:latest

# SCM
git:latest
github:latest
github-branch-source:latest

# Credentials and secrets
credentials:latest
credentials-binding:latest
aws-secrets-manager-credentials-provider:latest

# Configuration as code
configuration-as-code:latest

# Authorization
role-strategy:latest
matrix-auth:latest

# Shared libraries
workflow-cps-global-lib:latest

# Agents and Docker
docker-workflow:latest
kubernetes:latest

# Notifications
slack:latest
email-ext:latest

# Build tools
maven-plugin:latest
nodejs:latest

# Security
script-security:latest
```

> **Note on `latest` vs pinned versions:** In a real production manifest, replace `latest` with an explicit version number (e.g., `git:5.2.1`). Use `latest` only in staging where you are vetting updates. Pin versions in production so that a plugin release never changes behavior unannounced.

### Backup/restore runbook (save as `runbook-restore.md` in your ops repo)

```markdown
# Jenkins Restore Runbook

**Owner:** Platform SRE  
**Last tested:** YYYY-MM-DD  
**RTO target:** 60 minutes  
**RPO target:** 24 hours (nightly backup)

## Prerequisites
- Access to the backup bucket (s3://acme-jenkins-backups)
- Jenkins Docker image pinned to production version (see infra repo)
- LDAP_MANAGER_DN and LDAP_MANAGER_PASSWORD in the secrets manager
- JCasC YAML at git@github.com/acme/jenkins-config.git (main branch)

## Steps

### 1. Provision the host (5 min)
Run the Terraform module in infra/jenkins/ to create the EC2 instance.
```bash
cd infra/jenkins && terraform apply
```

### 2. Pull the backup (5 min)
```bash
aws s3 cp s3://acme-jenkins-backups/latest/ /var/jenkins_home_restore/ --recursive
```

### 3. Restore secrets FIRST (2 min)
```bash
cp -r /var/jenkins_home_restore/secrets/ /var/jenkins_home/secrets/
chmod 700 /var/jenkins_home/secrets/
```

### 4. Restore core config files (2 min)
```bash
cp /var/jenkins_home_restore/config.xml /var/jenkins_home/
cp /var/jenkins_home_restore/credentials.xml /var/jenkins_home/
cp -r /var/jenkins_home_restore/users/ /var/jenkins_home/users/
cp -r /var/jenkins_home_restore/nodes/ /var/jenkins_home/nodes/
```

### 5. Install plugins from manifest (10 min)
```bash
jenkins-plugin-cli --plugin-file /etc/jenkins/plugins.txt \
  --jenkins-update-center https://updates.jenkins.io/update-center.json
```

### 6. Apply JCasC (2 min)
```bash
git clone git@github.com/acme/jenkins-config.git /etc/jenkins/casc
export CASC_JENKINS_CONFIG=/etc/jenkins/casc/jenkins.yaml
```

### 7. Start Jenkins (3 min)
```bash
docker run -d \
  -p 8080:8080 \
  -v /var/jenkins_home:/var/jenkins_home \
  -e CASC_JENKINS_CONFIG=/etc/jenkins/casc/jenkins.yaml \
  -e LDAP_MANAGER_DN=$(aws secretsmanager get-secret-value --secret-id jenkins/ldap-manager-dn --query SecretString --output text) \
  -e LDAP_MANAGER_PASSWORD=$(aws secretsmanager get-secret-value --secret-id jenkins/ldap-manager-password --query SecretString --output text) \
  jenkins/jenkins:lts-jdk17
```

### 8. Reconnect agents (5 min)
Log in as admin. Go to Manage Jenkins → Nodes. For each agent, click "Launch agent".

### 9. Verify (10 min)
- Log in as a regular developer (LDAP user). Confirm correct permissions.
- Trigger a canary build on a known-good pipeline.
- Confirm build completes and artifacts are published.
- Confirm credentials binding works (check that secrets are masked in console output).

## Rollback
If the restore fails, the previous instance is still running. Update DNS back to the old IP.
Escalate to the Jenkins platform team Slack channel: #platform-jenkins.
```

### One-page threat model template

```markdown
# Jenkins Threat Model — ACME Corp
**Date:** YYYY-MM-DD  **Author:** Platform SRE  **Review cycle:** Quarterly

## System diagram

  Developer workstation
        |
        | (HTTPS, authenticated)
        v
  [Jenkins Controller] ← LDAP (636/TLS) ← [Active Directory]
        |
        | (JNLP/TLS, agent secret)
        v
  [Build Agents] → [Artifact Store (S3)] → [Deploy targets]
        |
        v
  [SCM (GitHub)] — webhooks → Controller

## Top risks

| # | Risk | Likelihood | Impact | Control in place | Residual risk |
|---|---|---|---|---|---|
| 1 | Compromised developer account triggers malicious pipeline | Medium | High | SSO MFA, script sandbox, agent isolation | Medium — insider threat |
| 2 | Malicious plugin update introduces RCE | Low | Critical | Plugin staging, advisory subscription, pinned versions | Low |
| 3 | Agent compromise pivots to controller | Medium | High | Agent-to-controller security enabled, agents run as low-privilege user | Low-Medium |
| 4 | Credential theft from JENKINS_HOME | Low | Critical | secrets/ encrypted, backup encrypted at rest, access logs monitored | Low |
| 5 | JENKINS_HOME loss (disk failure, accidental deletion) | Low | High | Nightly backups to S3, quarterly restore drills | Low |

## Out of scope
- Attacks against the SCM provider itself
- Attacks against the artifact store
- Physical data center compromise
```

---

## Pitfalls

**Pitfall 1 — Disabling security "just for testing" and forgetting to re-enable it**

Jenkins has a feature where you can disable security entirely through a UI toggle. It exists for disaster recovery (locked-out admin). The failure mode is disabling it on a live instance to "quickly fix something" and then the instance sits open for days. The fix: treat security disable as a break-glass procedure. Put a calendar reminder to re-enable. Better: use the groovy script console (after authenticating as admin) to reset the admin password rather than disabling security.

**Pitfall 2 — Putting credentials in JCasC plaintext**

JCasC committed to Git is great. JCasC with production passwords in the YAML committed to Git is a credential exposure. The fix: use JCasC's `${ENV_VAR}` interpolation for all secrets. Inject the values from a secrets manager at startup, not from the YAML file.

**Pitfall 3 — Approving script security exceptions without reading them**

The Script Security approval queue accumulates. An admin tired of approvals approves a batch without reading. One of those calls is `Jenkins.instance.getAllItems()` traversed by a developer who wants to enumerate every credential across the instance. The fix: treat each approval like a code review. If you do not understand what a call does, reject it and ask the developer to restructure the pipeline to avoid it.

**Pitfall 4 — Backing up JENKINS_HOME but not testing the restore**

A backup you have never restored from is a hypothesis, not a guarantee. Backups silently fail. The master key gets separated from the credentials store. The backup completes but the target directory is empty. The fix: scheduled quarterly restore drills on a real (ephemeral) instance. Automate the restore process so a human cannot skip steps.

**Pitfall 5 — Treating JCasC as set-and-forget after the initial export**

You export the config, commit it, and never update it. Someone makes a critical change via the UI (adds a new LDAP group, changes the system message, configures a new tool). JCasC reloads and overwrites the change. Or worse, nobody reloads JCasC and the YAML diverges silently from the live config. The fix: ban UI configuration changes. If you need to change the config, change the YAML and reload. Set up an alert (log monitoring or a cron job) that detects when the live config and the YAML drift.

**Pitfall 6 — Running executors on the controller**

By default, Jenkins runs builds on the controller. This means pipeline code (Groovy, shell) runs on the same JVM and the same machine as the one with full access to JENKINS_HOME and all credentials. The fix: set the controller's number of executors to zero (`numExecutors: 0` in JCasC). All builds run on agents. The controller orchestrates; it never executes untrusted build code.

**Pitfall 7 — Using a single admin account for automation**

Many teams configure their automated jobs to authenticate as the single Jenkins admin. If that account is also a human user's account, it is two risks: the human's password change breaks automation, and a compromised automation credential gives full admin access. The fix: create dedicated service accounts with the minimum permissions needed for automation. Use API tokens, not passwords, and rotate them on a schedule.

**Pitfall 8 — Installing every plugin that sounds useful**

Plugin sprawl is slow-motion risk accumulation. Each installed plugin is code in the JVM, a potential CVE surface, a potential compatibility conflict, and a maintenance burden. The fix: establish a plugin review process. Treat a new plugin installation like a dependency in your application code — require a justification, a security review, and an owner who will watch for updates.

---

## Terms Used

**JCasC (Jenkins Configuration as Code)** — a Jenkins plugin that reads a YAML file and applies it as the system configuration, replacing manual UI configuration.

**Script Security plugin** — a plugin that interposes a sandbox around Groovy pipeline code, blocking calls that are not on an approved whitelist.

**Script Approval** — the mechanism by which a Jenkins administrator reviews and explicitly permits specific Groovy method calls that are blocked by the sandbox.

**Agent-to-Controller Security** — the subsystem that controls what actions an agent process is permitted to take on the controller, preventing a compromised agent from escalating to controller access.

**RBAC (Role-Based Access Control)** — an authorization model where permissions are assigned to named roles, and users or groups are assigned to those roles, rather than permissions being granted directly to users.

**Matrix-based security** — a Jenkins authorization strategy that presents permissions as a grid of users/groups × permission bits, all configurable explicitly.

**LDAP (Lightweight Directory Access Protocol)** — a protocol for querying a directory of users and groups, used by Jenkins to delegate authentication to a corporate identity store.

**SAML / OIDC** — federation protocols used by modern identity providers (Okta, Azure AD, etc.) to provide single sign-on, allowing Jenkins to trust the IdP's authentication assertions.

**API token** — a per-user credential for non-browser access to Jenkins (CLI, scripts, webhooks), distinct from the user's password and independently revokable.

**JENKINS_HOME** — the root directory on disk where Jenkins stores all persistent state: job configurations, build history, credentials, plugin JARs, and the master encryption key.

**Master key** — the encryption key stored in `JENKINS_HOME/secrets/` that Jenkins uses to encrypt credentials at rest. Without it, credentials.xml cannot be decrypted.

**Plugin manifest** — a text file listing plugin names and their pinned versions, used to install a reproducible plugin set via `jenkins-plugin-cli`.

**Thin Backup** — a Jenkins plugin that creates scheduled backups of JENKINS_HOME, configurable to exclude large or regeneratable directories.

**RTO (Recovery Time Objective)** — the target elapsed time from disaster declaration to a restored, working system.

**RPO (Recovery Point Objective)** — the maximum acceptable age of the data you restore from, i.e., how much data you are willing to lose.

**Threat model** — a structured analysis of a system's attack surface, identifying assets, threats, likelihoods, impacts, and the controls that reduce risk.

**JNLP secret** — the shared secret that authenticates an agent's connection to the controller over the remoting channel.

**Least privilege** — the security principle of granting each identity only the permissions it needs for its defined function, and no more.

---

## Going Deeper

**Authentication hardening** — read the Jenkins documentation on the OWASP security best practices page, and the Keycloak or Okta integration guides. Explore audit logging via the Audit Trail plugin, which writes a log of every configuration change and build action to a tamper-evident file.

**Advanced JCasC** — investigate the `exportConfig` REST API endpoint for diffing live config against a known-good baseline. Look at the `globalLibraries` section of JCasC for codifying your shared library configuration (built in L07).

**Automated security scanning** — tools like OWASP dependency-check can be run as a pipeline stage to scan your installed plugins against the National Vulnerability Database. Wire this into a nightly build to get proactive CVE alerts without waiting for the Jenkins advisory list.

**High availability** — Jenkins in its default form is a single point of failure. The path to HA involves externalizing state (build records, artifacts, configuration) off the controller and running a hot-standby or an active-passive pair. This is the first topic in L10.

**Bridge to L10** — you have hardened a single Jenkins instance. The next rung asks: what does it look like to run Jenkins at organizational scale — multiple controllers, dozens of teams, thousands of builds per day — and when does the honest answer become "migrate to a managed cloud CI service"? L10 is the architect's view: topology decisions, autoscaling agents, total cost of ownership, and the keep-vs-migrate decision framework.
