# Security

> Security failures are asymmetric: doing it right is cheap; doing it wrong leaks every customer's data in one silent moment you can never undo.

---

### Authn & authz

- **No auth on internal endpoints** — Treat every endpoint as public from day one; add auth middleware unconditionally and rely on network controls only as a second layer, never the first.
- **Client-side authorization** — Enforce all permission checks server-side; the client is attacker-controlled. UI hiding is UX, not security.
- **IDOR: ID taken without ownership check** — After fetching a record by ID, assert `record.owner_id === authed_user_id` (or equivalent) before returning or mutating it. Never trust that guessing IDs is "hard."

```js
const record = await db.records.findById(id);
if (record.ownerId !== req.user.id) {
  return res.status(404).send(); // 404, not 403 — don't confirm existence to a non-owner
}
```
*The ownership check gates every fetch-by-ID before the record is ever returned.*

- **Unverified JWT / `alg:none`** — Always verify the signature with a fixed allowed-algorithm list (e.g., `algorithms=["HS256"]`); reject tokens that specify `alg:none` or an unexpected algorithm.

```js
const payload = jwt.verify(token, publicKey, { algorithms: ['RS256'] });
```
*Pinning `algorithms` explicitly rejects a token that claims `alg: none` or an algorithm-confusion attack.*
- **Long-lived tokens with no revocation** — Issue short-lived access tokens (≤15 min) plus refresh tokens stored server-side with a revocation table; invalidate on logout, password change, and privilege change.
- **Session cookies missing security flags** — Set `HttpOnly; Secure; SameSite=Lax` (or `Strict`) on every session cookie; missing any one flag opens XSS theft or CSRF.
- **No rate limiting on auth endpoints** — Apply exponential backoff + lockout (e.g., 5 failures → 15 min lock) and IP-level rate limiting on `/login`, `/token`, and `/reset-password`.
- **No MFA on admin/privileged accounts** — Require TOTP or hardware key for any account that can read all data, deploy, or manage IAM; no exceptions for convenience.
- **Shared admin credentials** — Provision individual named accounts for every operator; shared credentials eliminate the audit trail and make rotation impossible without disruption.

---

### Input handling

- **SQL injection from string-concatenated queries** — Use parameterized queries or prepared statements exclusively; never interpolate user input into SQL strings (e.g., `db.query("SELECT … WHERE id = $1", [id])`).
- **Command injection from shell-passed input** — Never pass user input to `exec`, `spawn` with `shell: true`, or `subprocess.run(shell=True)`; use argument arrays and avoid the shell entirely.
- **Path traversal from unvalidated file paths** — Resolve the path with `path.resolve()` / `realpath`, then assert it starts with the intended base directory before opening it.
- **SSRF: fetching a user-supplied URL server-side** — Validate URLs against an explicit allowlist of hosts/schemes; block private IP ranges (RFC 1918, `169.254.x.x`) at the HTTP client layer before making the request.
- **XSS from unescaped user content** — Use framework-native templating that auto-escapes by default (React JSX, Jinja2 autoescape); never set `innerHTML` or `dangerouslySetInnerHTML` with user data.
- **Unsafe XML/YAML parsing / untrusted deserialization** — Disable external entity expansion (`LIBXML_NOENT` off, `XXE` disabled), use `yaml.safe_load` not `yaml.load`, and never deserialize untrusted binary blobs with language-native serializers.
- **CSRF on state-changing requests** — Use `SameSite=Lax/Strict` cookies plus a CSRF token on any non-idempotent endpoint that relies on cookie auth; verify the token server-side.
- **Open redirects** — Validate redirect targets against an explicit allowlist of internal paths or trusted domains; never pass raw user-supplied URLs to `Location:` headers.
- **Mass assignment / over-posting** — Explicitly allowlist the fields the client may set (e.g., `params.permit(:name, :email)`); never pass the raw request body directly to an ORM `create`/`update` call.

---

### Secrets & infrastructure

- **Hardcoded secrets in source** — Store all credentials in environment variables or a secrets manager (Vault, AWS Secrets Manager); add a pre-commit hook (e.g., `gitleaks`, `detect-secrets`) to catch leaks before push.
- **Secrets leaking into logs/error trackers** — Scrub sensitive fields (tokens, passwords, keys) before logging; configure Sentry/Datadog with `denyUrls` and field-masking rules.
- **Overly permissive IAM** — Grant the minimum permissions a service actually uses; audit with `aws iam get-account-authorization-details` or equivalent and remove wildcard `*` actions.
- **Public S3 buckets / blob storage** — Default all buckets to `BlockPublicAcls: true`; serve user-uploaded content via pre-signed URLs or a CDN proxy, never a public bucket URL.
- **Permissive CORS with credentials** — Never pair `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`; reflect the `Origin` header only for an explicit allowlist.
- **Verbose production errors** — Return generic error messages to clients in prod; log full stack traces server-side only. Strip `X-Powered-By`, `Server`, and version headers.
- **No dependency CVE scanning** — Run `npm audit` / `pip-audit` / `trivy` in CI and fail the build on high-severity findings; enable Dependabot or Renovate for automated PRs.
- **`curl | sh` and unverified scripts** — Pin third-party scripts to a specific commit SHA and verify checksums; never pipe untrusted remote content directly to a shell in CI or production.

---

### Data protection

- **PII in URLs** — Never put user IDs, emails, or tokens in query strings or path segments that appear in logs, referrer headers, and analytics; use POST bodies or headers instead.
- **No encryption at rest or in transit** — Enforce TLS 1.2+ everywhere (HSTS preload); encrypt sensitive columns at rest using field-level encryption or a KMS-managed key, not just full-disk encryption.
- **Logging more PII than necessary** — Log the minimum needed to debug (e.g., a hashed user ID, not the email or SSN); every extra field you log becomes part of your breach exposure.

---

## Pre-flight checklist

- [ ] **Auth & authz** — Every endpoint has server-side auth; ownership checked on every ID; JWT alg pinned; tokens short-lived with revocation; admin accounts have MFA; no shared creds.
- [ ] **Session cookies** — `HttpOnly; Secure; SameSite=Lax` on all session cookies.
- [ ] **Rate limiting** — Auth endpoints rate-limited and locked out after repeated failures.
- [ ] **Injection** — Parameterized SQL; no shell interpolation; paths resolved + bounded; URLs allowlisted before server-side fetch.
- [ ] **Output encoding** — All user content HTML-escaped by default; no raw `innerHTML`; CSRF token on state-changing routes.
- [ ] **Parsing** — XXE disabled; `safe_load` for YAML; no native deserialization of untrusted data.
- [ ] **Secrets** — No credentials in source; pre-commit secret scanner enabled; secrets masked in logs and error trackers.
- [ ] **IAM & storage** — Least-privilege roles; all storage buckets private; no wildcard CORS + credentials.
- [ ] **Errors & headers** — Prod returns generic errors; version headers stripped.
- [ ] **Dependencies** — CVE scan in CI; no unverified `curl | sh` in pipelines.
- [ ] **PII hygiene** — No PII in URLs; TLS enforced + HSTS; sensitive columns encrypted; log the minimum needed.
