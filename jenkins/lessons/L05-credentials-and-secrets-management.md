# L05 — Credentials and Secrets Management
> **The lock before the door**: secrets that live in the Jenkinsfile are already leaked — the safe path runs through the credentials store, never the repo.

**Tier:** Intermediate  ·  **Lesson handle:** Store a secret in the credentials store, consume it in a pipeline two ways (`environment`/`credentials()` binding and a `withCredentials` block), prove it is masked in the console log, scope it to a folder so only one team's jobs can read it, and write a short note on why secrets must never be echoed or baked into the Jenkinsfile.

---

## Intuition

Imagine you are the head of security for a building. Every employee needs a key card to open certain doors. You have two terrible options and one good one.

**Terrible option A:** Photocopy the master key and tape a copy to every employee's locker. Anyone who can see the locker can read the key. This is what happens when you paste a password directly into a Jenkinsfile and commit it to the repo — every developer, every GitHub fork, every future contractor who ever touches the repository gets a copy of the secret.

**Terrible option B:** Hand the key card to one guard who stands at the door all day. Scale is impossible and the guard becomes a single point of failure. This is what happens when one person manually SSHes into the agent to paste credentials into an environment file that is never audited or rotated.

**The good option:** Issue key cards through a managed access control system. The system knows which card exists, who is allowed to request it, revokes cards that expire, and logs every use — but the actual encoded value of the card never gets printed on a Post-it note. This is Jenkins' credentials store: a centralized, encrypted, audited vault that issues secrets to pipelines at runtime, masks them in logs immediately, and lets you rotate the underlying value without touching a single Jenkinsfile.

The mental model for this lesson is **late binding**. Your pipeline does not contain the secret. It contains a *reference* — a credential ID — that Jenkins resolves into the actual value at execution time, injects it into memory, and then throws it away when the step finishes. The Jenkinsfile you commit to Git is safe to read. The secret value never appears in that file. The only place the secret lives is in Jenkins' encrypted credential store (or, even better, an external vault that Jenkins reaches out to at build time).

---

## What's actually happening

### The credentials store

Jenkins ships with a built-in credentials subsystem provided by the **Credentials Plugin** (almost always pre-installed). All stored credentials live in an encrypted file inside `JENKINS_HOME/credentials.xml`. The master encryption key is stored separately in `JENKINS_HOME/secrets/master.key`. If you ever back up a Jenkins instance, these two artifacts must travel together — the XML alone is useless without the key.

```xml
<com.cloudbees.plugins.credentials.impl.StringCredentialsImpl>
  <id>my-api-token</id>
  <description>API token for deployment service (dev)</description>
  <secret>{AQAAABAAAA...encrypted-with-master.key...}</secret>
</com.cloudbees.plugins.credentials.impl.StringCredentialsImpl>
```
*A secret-text credential as it sits in `credentials.xml` — the `<secret>` value is unreadable without `secrets/master.key`.*

### Credential types

Jenkins supports several credential types out of the box. Which type you choose determines how Jenkins presents the secret to your pipeline:

| Type | What it stores | How it arrives in the build |
|---|---|---|
| **Username with password** | A username string and a password string | Two separate env vars, or a `$var_USR` / `$var_PSW` pair |
| **Secret text** | A single opaque string (token, API key) | One env var |
| **SSH Username with private key** | An SSH private key, optional passphrase | Injected into an SSH agent or written to a temp file |
| **Secret file** | An arbitrary binary or text file | Written to a temporary file path; path injected as env var |
| **Certificate** | A PKCS#12 keystore | Written to a temp keystore file |

The credential subsystem serialises all of these to `credentials.xml` using the `hudson.util.Secret` encryption wrapper. When a build requests a credential by ID, Jenkins decrypts the value in memory, hands it to the requesting binding, and marks the raw string for masking in the log output.

### Scope and domains

Every credential has a **scope**:

- **System** — available only to Jenkins internals (SCM polling, system-level connections). Pipeline steps cannot access system-scoped credentials.
- **Global** — available to all jobs on the controller. This is the default when you create a credential from the top-level "Credentials" page.
- **Folder** — available only to jobs that live inside a specific folder (and its subfolders). This is the recommended scope for multi-team installations.

Within a scope, credentials can also be organised into **domains** — logical groupings that optionally restrict which hosts or URLs a credential is valid for. Domains are an advanced feature; most teams start with the `(global)` domain inside each scope and add domain restrictions later when they need to prevent a credential from being sent to an unexpected host.

### Binding mechanisms

There are two pipeline APIs for consuming credentials:

**1. `environment` block with `credentials()` helper (declarative only)**

```groovy
environment {
    DEPLOY_TOKEN = credentials('my-deploy-token-id')
}
```

Jenkins resolves `my-deploy-token-id` before the first stage runs and populates environment variables for the entire pipeline. For a secret-text credential, you get one variable (`DEPLOY_TOKEN`). For a username-with-password credential, you get three: `DEPLOY_TOKEN` (the combined `user:pass` string), `DEPLOY_TOKEN_USR`, and `DEPLOY_TOKEN_PSW`.

**2. `withCredentials` block (works in both declarative and scripted)**

```groovy
withCredentials([usernamePassword(
        credentialsId: 'my-dockerhub-creds',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_PASS')]) {
    sh 'docker login -u "$DOCKER_USER" -p "$DOCKER_PASS"'
}
```

The `withCredentials` block gives you explicit control over variable names and limits the credential's lifetime to that block. Outside the block, the variables do not exist. This is the preferred pattern when you only need a credential for one step — it limits exposure and makes the dependency obvious.

### Masking

After Jenkins injects a credential, it registers the raw value with the **log masker**. Any subsequent output on stdout or stderr that contains the raw value is replaced with `****` before the line is written to the build log. This masking is not perfect — it can be defeated by base64-encoding the secret, splitting it across multiple echo calls, or writing it to a file and then catting the file — but it catches the most common accidental exposures. The correct rule is: **never deliberately print or echo a secret**, and never use set -x in a shell step that has credentials in scope.

### Folder-level scoping in practice

Jenkins' **Folders Plugin** (used by most real-world Jenkins installations) treats a folder as an independent namespace with its own credentials store. A credential stored at the folder level is only visible to jobs inside that folder. A job in `/TeamA/my-service` cannot access credentials in `/TeamB/`, and vice versa. This is the primary isolation mechanism for multi-team Jenkins installations — you delegate credential management to each team's folder admin rather than requiring a global admin to control every secret.

The resolution order when a pipeline looks up a credential ID is:
1. The job's enclosing folder (innermost first)
2. Ancestor folders outward
3. The global credentials store

A credential in an inner folder *shadows* a global credential with the same ID. Teams use this to override a global default (say, a shared read-only registry token) with a team-specific write token, without touching anyone else's configuration.

```mermaid
flowchart TD
    A["Pipeline references credential ID"] --> B{"Found in job's<br/>enclosing folder?"}
    B -->|Yes| C["Use folder-scoped credential"]
    B -->|No| D{"Found in an<br/>ancestor folder?"}
    D -->|Yes| E["Use ancestor folder credential"]
    D -->|No| F{"Found in global store?"}
    F -->|Yes| G["Use global credential"]
    F -->|No| H["Build fails: no credentials found for id"]
```
*Innermost scope wins — a folder credential shadows a global one with the same ID before the lookup ever reaches it.*

---

## The workflow (copy this)

### Part 1 — Store a secret in the credentials store

**Step 1: Open the credentials UI**

From the Jenkins dashboard, navigate to **Manage Jenkins → Credentials → System → Global credentials (unrestricted)**. Click **Add Credentials**.

**Step 2: Create a secret-text credential**

- Kind: **Secret text**
- Scope: **Global**
- Secret: paste your secret value (e.g., a fake API token like `s3cr3t-t0k3n-abc123` for practice)
- ID: `my-api-token`  ← this is the string your pipeline will reference
- Description: something meaningful like `"API token for deployment service (dev)"`

Click **Create**. The raw value is now encrypted inside `JENKINS_HOME/credentials.xml` and you will never see it in plaintext through the UI again (Jenkins shows `••••••••` on all subsequent views).

**Step 3: Create a username-with-password credential**

Add a second credential:
- Kind: **Username with password**
- Scope: **Global**
- Username: `deploy-bot`
- Password: `hunter2` (a placeholder for practice)
- ID: `my-dockerhub-creds`
- Description: `"Docker Hub credentials for deploy-bot account"`

Click **Create**.

---

### Part 2 — Consume credentials two ways in a pipeline

Create a new Pipeline job (or add a `Jenkinsfile` to a repo, as you learned in L02). Use the following pipeline to demonstrate both binding styles:

```groovy
pipeline {
    agent any

    // Method 1: environment-block binding.
    // The credential is resolved once, before any stage runs.
    // It is available as an env var for the entire pipeline.
    environment {
        API_TOKEN   = credentials('my-api-token')
        DOCKER_CREDS = credentials('my-dockerhub-creds')
    }

    stages {
        stage('Show environment binding') {
            steps {
                // This demonstrates the triple-variable expansion for
                // username-with-password credentials.
                echo "Docker username is: ${env.DOCKER_CREDS_USR}"
                // The password is masked automatically — the next line
                // will print **** in the log, not the real value.
                echo "Docker password (should be masked): ${env.DOCKER_CREDS_PSW}"
                // Combined user:pass string — also masked.
                echo "Combined (should be masked): ${env.DOCKER_CREDS}"
            }
        }

        stage('Use withCredentials block') {
            steps {
                // Method 2: withCredentials block.
                // Variables are scoped to this block only.
                // Outside the block, MY_TOKEN does not exist.
                withCredentials([string(credentialsId: 'my-api-token',
                                        variable: 'MY_TOKEN')]) {
                    sh '''
                        echo "Token length: ${#MY_TOKEN}"
                        # The actual value is masked in the log.
                        # This would print ****, not the token:
                        echo "Token value: $MY_TOKEN"
                    '''
                }
            }
        }

        stage('Prove the block is scoped') {
            steps {
                // MY_TOKEN is NOT available here.
                // This step will print an empty string (or error),
                // not the token value — proving the scope is respected.
                sh 'echo "MY_TOKEN outside block: ${MY_TOKEN:-<not set>}"'
            }
        }
    }

    post {
        always {
            echo 'Pipeline complete.'
        }
    }
}
```

Run the pipeline. In the console output you should see:
- `Docker username is: deploy-bot` — username is not masked (it is not a secret)
- `Docker password (should be masked): ****` — password is masked
- `Combined (should be masked): ****` — combined string is masked
- `Token length: 20` — the length computation is not masked (a small information leak, which is why you should be careful even with indirect uses)
- `Token value: ****` — the token itself is masked
- `MY_TOKEN outside block: <not set>` — confirms scope is limited to the block

---

### Part 3 — Scope a credential to a folder

**Step 1: Create a folder**

From the Jenkins dashboard, click **New Item**, name it `team-alpha`, and choose **Folder**. Save it.

**Step 2: Add a folder-scoped credential**

Open the `team-alpha` folder. In the left sidebar, click **Credentials**. You will see that this folder has its own credential store. Click **Add Credentials**.

- Kind: **Secret text**
- Scope: **Global** (global *within this folder*, not across all of Jenkins)
- Secret: `alpha-only-token-xyz`
- ID: `team-alpha-deploy-token`
- Description: `"Deploy token for Team Alpha only"`

Click **Create**.

**Step 3: Create a job inside the folder**

Inside `team-alpha`, create a new Pipeline job. Use this pipeline to verify the folder-scoped credential is accessible:

```groovy
pipeline {
    agent any
    stages {
        stage('Access folder-scoped credential') {
            steps {
                withCredentials([string(credentialsId: 'team-alpha-deploy-token',
                                        variable: 'ALPHA_TOKEN')]) {
                    echo "Got the token (masked): ${ALPHA_TOKEN}"
                }
            }
        }
    }
}
```

This job will succeed because it lives inside the folder that owns the credential.

**Step 4: Verify isolation**

Create a Pipeline job at the *root* level (outside the `team-alpha` folder). Try to reference the same credential ID `team-alpha-deploy-token`. The job will fail with a message like:

```
ERROR: No credentials found for id "team-alpha-deploy-token"
```

This is the isolation guarantee working correctly. A root-level job has no path through its folder ancestors to the credential stored in `team-alpha`.

---

## Produce the artifact

This is the production-ready Jenkinsfile skeleton that embodies safe credential handling. Fill in the credential IDs that match your environment.

```groovy
pipeline {
    agent { label 'build-agent' }  // From L04: don't run on the controller

    // ── CREDENTIALS ──────────────────────────────────────────────────────────
    // Bind credentials you need for the full pipeline duration here.
    // Use withCredentials blocks inside stages for narrower scope.
    environment {
        // Username/password pair — expands to three env vars:
        //   REGISTRY_CREDS, REGISTRY_CREDS_USR, REGISTRY_CREDS_PSW
        REGISTRY_CREDS = credentials('container-registry-creds')
    }

    stages {
        stage('Build') {
            steps {
                sh 'make build'
            }
        }

        stage('Push image') {
            steps {
                // withCredentials block: prefer this when the secret is only
                // needed for one or two steps. Keeps scope tight.
                withCredentials([string(credentialsId: 'registry-push-token',
                                        variable: 'PUSH_TOKEN')]) {
                    sh '''
                        docker login registry.example.com \
                            -u "$REGISTRY_CREDS_USR" \
                            -p "$PUSH_TOKEN"
                        docker push registry.example.com/myapp:${BUILD_NUMBER}
                        docker logout registry.example.com
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(
                        credentialsId: 'deploy-server-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER')]) {
                    sh '''
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no \
                            "$SSH_USER@deploy.example.com" \
                            "systemctl restart myapp"
                    '''
                }
            }
        }
    }

    post {
        failure {
            // Never include credential variables in notification payloads.
            echo "Build ${BUILD_NUMBER} failed. Check the console for details."
        }
    }
}
```

Key decisions embedded in this skeleton:
- Registry credentials are bound at the `environment` level because they are shared across more than one stage.
- The push token uses `withCredentials` because it is only needed in one step.
- The SSH key uses `sshUserPrivateKey` — the most appropriate type for key-based auth, not a generic secret text.
- `docker logout` runs inside the same shell invocation so the session is cleaned up even if the push fails.
- The `post` block's failure notification deliberately omits any credential variable.

---

## Pitfalls

### 1. Printing secrets in echo or sh -x mode

**Mistake:**
```groovy
withCredentials([string(credentialsId: 'my-token', variable: 'TOKEN')]) {
    sh "echo DEBUG: token is $TOKEN"  // or: sh 'set -x; use_token $TOKEN'
}
```
`set -x` causes the shell to print every command before executing it. The masker works on the *output* lines that contain the known literal, but in `set -x` mode the command line itself (`+ use_token s3cr3t-t0k3n-abc123`) appears in the log, and the masker may not catch every form. **Fix:** never use `set -x` inside a shell step that has credentials in scope. Use `set -x` only in credential-free diagnostic stages.

### 2. Interpolating secrets into Groovy strings

**Mistake:**
```groovy
withCredentials([string(credentialsId: 'my-token', variable: 'TOKEN')]) {
    sh "curl -H 'Authorization: Bearer ${TOKEN}' https://api.example.com"
}
```
Using double quotes causes Groovy to expand `${TOKEN}` *before* the shell runs. The literal token value is now embedded in the command string and may appear in exception messages, thread dumps, or script approval logs. **Fix:** use single quotes so the shell performs the expansion at runtime, not Groovy at pipeline-compile time:
```groovy
sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com'
```

### 3. Hardcoding secrets in the Jenkinsfile or anywhere in the repo

**Mistake:**
```groovy
// DO NOT DO THIS
environment {
    DEPLOY_PASSWORD = 'hunter2'
}
```
Once a string is committed to a Git repository, it is effectively permanent — it lives in history even after deletion, in forks, in clones, in backup archives. **Fix:** create a credential in the Jenkins store and reference it by ID. If a secret has ever been committed to the repo, rotate it immediately (assume it is compromised) and then reference the new value through the credentials store.

### 4. Using global scope when folder scope is appropriate

**Mistake:** Creating every credential at the global level because "it's easier." On a 30-team Jenkins instance, every team's pipelines can now reference every other team's credentials by ID (if they know or guess the ID). **Fix:** create credentials at the narrowest scope that meets the need. For team-specific tokens, store them in the team's folder. Reserve global credentials for genuinely shared infrastructure (e.g., a read-only artifact proxy token that all teams use).

### 5. Storing secrets in parameters instead of credentials

**Mistake:**
```groovy
parameters {
    string(name: 'DEPLOY_TOKEN', defaultValue: '', description: 'Paste your token here')
}
```
Build parameters are stored in build records and are visible in plain text in the build history, accessible to anyone who can view the job. **Fix:** never use pipeline parameters to accept secrets. Use the credentials store, even for one-off runs. If a human needs to supply a secret per-run, store it as a credential and have the operator rotate it.

### 6. Forgetting that masking only catches the exact registered string

If a secret is `abc123` and your script runs `echo abc` followed by `echo 123` in separate commands, the masker does not reconstruct the combination. Similarly, if you run `echo abc123 | base64`, the output (`YWJjMTIz`) is not masked because it is a different string. Masking is a safety net for accidents, not a security boundary. The boundary is: **the secret must never enter the log at all**, masked or otherwise.

### 7. Not auditing credential usage

Jenkins does not have built-in credential audit logs out of the box. You will not know which jobs accessed which credentials unless you instrument it yourself (via the Audit Trail Plugin or external log aggregation). This matters when a token is compromised: without logs, you cannot determine which builds used it. **Fix:** install the Audit Trail Plugin and ensure build logs are shipped to a centralised log store before they age off.

### 8. Leaving SSH keys and certificates without expiry awareness

Jenkins will happily inject an expired SSH key or a certificate past its validity window. The build fails at the remote end with a cryptic error. **Fix:** document credential expiry dates in the Description field (`"Expires 2027-03-01 — rotate 2 weeks before"`). Set a calendar reminder. Consider an external secrets manager (see Going Deeper) that can rotate credentials automatically and update the Jenkins credential via API.

---

## Terms used

**Credentials Plugin**
The Jenkins plugin that provides the encrypted credential store, the UI for managing credentials, and the APIs (`credentials()`, `withCredentials`) that pipelines use to consume them. Almost always pre-installed.

**Credential ID**
The string key (e.g., `my-api-token`) used to look up a credential at pipeline runtime. The ID is committed to the Jenkinsfile; the value is never committed anywhere.

**Scope (credential)**
The visibility boundary of a credential: System (Jenkins internals only), Global (all jobs on the controller, or all jobs within a folder if created at folder level), or Folder (only jobs inside a specific folder hierarchy).

**Domain (credential)**
An optional grouping within a scope that restricts which hostnames or URL patterns a credential is valid for. Used in advanced configurations to prevent credentials from being sent to unexpected endpoints.

**`credentials()` helper**
A function used inside the `environment {}` block of a declarative pipeline to bind a credential to one or more environment variables for the duration of the entire pipeline.

**`withCredentials` block**
A pipeline step that binds one or more credentials to named variables for the duration of the block only. Available in both declarative and scripted pipeline. Preferred when the credential is only needed for a subset of steps.

**Binding**
The act of associating a credential ID with a specific environment variable name for the lifetime of a block or pipeline. The binding resolves the ID, decrypts the value, injects it into the shell environment, and registers it for masking.

**Masking**
Jenkins' mechanism for replacing known secret values with `****` in console output. Triggered automatically for any value that was bound via `credentials()` or `withCredentials`. Not a substitute for avoiding secret exposure — it is a last-resort safety net.

**`JENKINS_HOME/credentials.xml`**
The on-disk file where all Jenkins credentials are stored in encrypted form. Must be backed up together with the master encryption key (`JENKINS_HOME/secrets/master.key`).

**Folders Plugin**
The Jenkins plugin that provides the folder job type. Folders have their own credential namespaces, enabling team-level credential isolation without requiring separate Jenkins instances.

**Folder-scoped credential**
A credential stored inside a folder's credential store rather than the global store. Accessible only to jobs that are descendants of that folder.

**Secret resolution order**
The lookup chain Jenkins walks when a pipeline references a credential ID: innermost folder first, then ancestor folders, then global. An inner-folder credential with a given ID shadows a global credential with the same ID.

**External secrets manager**
A dedicated service (e.g., HashiCorp Vault, AWS Secrets Manager, Azure Key Vault) that stores secrets outside Jenkins and exposes them at runtime via a plugin or API call. Preferred over Jenkins' built-in store for production environments that require automatic rotation, fine-grained audit logs, or cross-system credential sharing.

**`sshUserPrivateKey` binding**
A `withCredentials` binding type that writes an SSH private key to a temporary file, sets the file path as an environment variable, and cleans up the file when the block exits.

**`usernamePassword` binding**
A `withCredentials` binding type that splits a username-with-password credential into two named environment variables.

**`string` binding**
A `withCredentials` binding type for secret-text credentials that injects the value into a single named environment variable.

---

## Going deeper

### Integrate an external secrets manager (the production pattern)

The built-in credentials store is encrypted, but its master key lives on the same disk as the encrypted data. A compromise of the Jenkins host compromises both. For production environments handling sensitive data, the standard answer is to push secrets out of Jenkins entirely and into a dedicated secrets manager:

- **HashiCorp Vault** — The HashiCorp Vault Plugin lets a pipeline authenticate to Vault using a Jenkins-managed AppRole credential (a token you store in Jenkins), fetch a secret from Vault at runtime, and inject it as an environment variable. The actual database password or signing certificate never lives in `JENKINS_HOME` at all — Jenkins only holds a short-lived lease token.
- **AWS Secrets Manager / Parameter Store** — If your agents run on EC2 or ECS with an IAM role, you can call `aws secretsmanager get-secret-value` from a shell step without storing any credentials in Jenkins at all. The agent's IAM role is the credential.
- **Azure Key Vault / GCP Secret Manager** — Similar pattern with managed identity.

The plugin ecosystem provides wrappers for most of these, but even a raw `curl` or CLI call inside a `withCredentials` block that holds only a thin API key (rather than the full secret) dramatically reduces what is stored in Jenkins.

### Credential rotation without pipeline changes

One of the key benefits of the late-binding model is that rotating a secret requires changing only the credential store entry, not the Jenkinsfile. The pipeline references the ID `my-api-token`; you replace the underlying value in the credentials UI or via the Jenkins API; every subsequent build picks up the new value automatically. Build in a rotation cadence from the start — secrets that are never rotated tend to be the ones that are eventually leaked.

### The Jenkins Credentials Binding Plugin in depth

The Credentials Binding Plugin (which provides `withCredentials`) ships additional binding types beyond the common ones covered here, including `usernameColonPassword` (formats as `user:pass`), `dockerCert` (for Docker TLS), and `file` (for arbitrary secret files). The plugin's documentation lists all binding types and their variable conventions — worth reading once you move beyond username/password and tokens.

### Audit and compliance

For regulated environments, look at the **Audit Trail Plugin** and **Job Configuration History Plugin** together. The former logs credential accesses (which job triggered which credential lookup); the latter snapshots job configuration changes over time. Pair both with a SIEM or centralised log store and you can answer audit questions like "who changed the deploy credential on date X?" and "which builds accessed the production database token last month?"

---

**Bridge to L06:** Now that secrets are safely bound into the environment, the next rung asks what happens when your pipeline logic itself becomes complex — conditional branches that depend on runtime values, loops, dynamic stage generation. Declarative syntax hits a ceiling. L06 introduces Scripted Pipeline and the Groovy/CPS execution model, giving you the tools to write imperative logic where you need it while understanding why the declarative style should remain your default.
