# Authentication, Authorization, and URL Rewrite
> **Own the front door**: Position identity verification and URL canonicalization at the server edge so your application receives clean, authenticated requests before it runs a single line of code.

**Tier:** Advanced  ·  **Lesson handle:** Configure Windows Authentication on an intranet app and confirm the authenticated principal flows to the app, then author a URL Rewrite ruleset that canonicalizes the host and path and redirects legacy URLs; explain when each request is redirected (client sees it) versus rewritten (transparent) and the Kerberos delegation pitfall.

---

## Intuition

Imagine a large office building with a security desk in the lobby and a receptionist who normalizes every visitor's name before printing their badge. Two things happen before any employee even sees the visitor: the guard checks their ID, and the receptionist corrects "Bob Smith" to "Robert Smith, Contractor" so everyone inside knows exactly who they're dealing with. Neither the guard nor the receptionist is part of any individual department — they're shared infrastructure that every department benefits from without knowing the details.

IIS authentication and URL Rewrite are exactly those two roles.

**Authentication** is the lobby guard. IIS intercepts the HTTP request before it reaches your application and challenges the client to prove who they are — via a browser negotiation, a certificate, or a plain username/password dialog. By the time the request crosses the threshold into your app, a verified identity is already attached.

**URL Rewrite** is the receptionist. Before passing the request deeper into the pipeline, it normalizes what it received: strips `www.` from the hostname, upgrades `http://` to `https://`, maps a legacy `/products/widget-42` path to `/catalog/items/42`. The application never sees the raw, dirty URL — it sees the canonical form the rewrite rule dictated.

The **authorization rules** layer sits between those two: once IIS knows who the visitor is, it can decide whether they're even allowed on this floor before ever calling the elevator (your application).

When you own all three — authentication scheme, authorization rules, and URL shape — you push a massive amount of cross-cutting logic out of your application code and into durable, version-controllable IIS configuration.

---

## What's actually happening

### The IIS authentication pipeline

IIS ships with several authentication modules, each implemented as a native module in the pipeline (see L05). Only one module actually *authenticates* — the others either challenge, pass through, or deny. Each module is registered independently and can be enabled or disabled per site, per application, even per folder via `web.config`.

**Anonymous Authentication**
When enabled, any unauthenticated request that makes it through all other modules is accepted and runs under the *anonymous user identity*. By default this is `IUSR` — a built-in local account with intentionally narrow permissions. This is distinct from the application pool identity (e.g., `IIS AppPool\MyApp`), which is the process credential. The anonymous user is the *request* credential used for file system ACL checks when IIS reads static files. If you want anonymous file access to use the pool identity instead of `IUSR`, you enable **"Connect as Application Pool Identity"** on the anonymous authentication settings — a common requirement when your pool runs as a managed service account that owns the content directory.

**Basic Authentication**
The browser pops a plain username/password dialog. Credentials are sent base-64 encoded in the `Authorization: Basic` header — not encrypted, so Basic auth over plain HTTP is a serious mistake. Always pair Basic auth with TLS (L07). IIS validates the credentials against local or domain accounts via the Win32 `LogonUser` API. The resulting Windows identity is attached to the request. Basic auth works over any HTTP client, which makes it popular for APIs and legacy integration scenarios.

**Windows Authentication (Negotiate / NTLM / Kerberos)**
This is the intranet workhorse. The client and server negotiate a challenge-response protocol through a series of `401 Unauthorized` / `Authorization: Negotiate <token>` exchanges. No password ever crosses the wire in cleartext.

The `Negotiate` provider tries Kerberos first; if it fails (wrong SPN, not domain-joined, etc.) it falls back to NTLM. NTLM is a challenge-response protocol that works in workgroup and cross-forest scenarios but does *not* support credential delegation. Kerberos uses tickets issued by the domain controller and *does* support delegation — which is both its power and its trap (see Pitfalls).

When Windows Authentication succeeds, IIS attaches a `WindowsIdentity` to the request. In ASP.NET Core (L06), that identity is surfaced via `HttpContext.User` when you configure the Windows auth middleware.

```mermaid
sequenceDiagram
    participant Browser
    participant IIS

    Browser->>IIS: GET /report (no credentials)
    IIS->>Browser: 401 Unauthorized, WWW-Authenticate: Negotiate
    Browser->>IIS: GET /report, Authorization: Negotiate <token1>
    IIS->>Browser: 401 Unauthorized, WWW-Authenticate: Negotiate <token2>
    Note over Browser,IIS: One or more round trips to complete<br/>the Kerberos or NTLM challenge-response
    Browser->>IIS: GET /report, Authorization: Negotiate <final token>
    IIS->>Browser: 200 OK, WindowsIdentity attached to request
```
*No password crosses the wire — the browser negotiates a token exchange transparently once it holds a domain session.*

**Client Certificate Mapping**
Requires TLS with client certificates (L07). IIS reads the certificate from the TLS handshake and maps it to a Windows account — either via Active Directory (DS mapper) or a locally configured one-to-one / many-to-one mapping table. This is the most friction-free form of machine-to-machine authentication: no password prompts, no browser interaction.

**The authentication module order matters.** IIS evaluates them in a fixed internal order, not the order you list them in configuration. Anonymous is always last — it is the catch-all when nothing else claimed the request. Windows auth, Basic, and Digest run before Anonymous. You can enable multiple schemes simultaneously; some clients prefer one, some prefer another.

### How the authenticated identity reaches your application

For classic ASP.NET (MVC, Web Forms), IIS integrates directly: it sets `Thread.CurrentPrincipal` and `HttpContext.Current.User` before your code runs. You call `User.Identity.Name` and get the domain username.

For ASP.NET Core (the primary target audience of this guide), the ANCM (L06) is the bridge. In **in-process** hosting, the Windows token is available to the CLR natively. In **out-of-process** hosting, the token is forwarded via the `MS-ASPNETCORE-WINAUTHTOKEN` HTTP header, and the ASP.NET Core Windows Authentication middleware reads it. Either way, you need `UseAuthentication()` in your middleware pipeline and the `NegotiateAuthenticationHandler` (or the IIS integration helper `services.AddAuthentication(IISDefaults.AuthenticationScheme)`) wired up for the identity to appear correctly.

### IIS Authorization Rules

Authorization Rules (the `<authorization>` section in `web.config` or set via IIS Manager) are evaluated *after* authentication. They are a blunt instrument: allow or deny, by verb (GET, POST), by user, by role, by IP. They run inside the `UrlAuthorizationModule`.

```xml
<system.web>
  <authorization>
    <allow roles="DOMAIN\IntranetUsers" />
    <deny users="*" />
  </authorization>
</system.web>
```

The rules are evaluated top-down; the first match wins. This particular snippet allows anyone in the `DOMAIN\IntranetUsers` group and denies everyone else — producing a `401` or `403` for unauthorized callers before the request touches your application code.

**IP and Domain Restrictions** is a separate feature (requires the "IP and Domain Restrictions" role service). It enforces rules based on the client's IP address or reverse-DNS hostname, before authentication even runs. Useful for locking an admin endpoint to a known management subnet.

### The URL Rewrite module

URL Rewrite is a free, separately installed IIS module (download from the IIS.net extensions gallery; verify current availability there). Once installed, it adds `<rewrite>` sections to `web.config` and exposes rules in IIS Manager under each site.

A rule has three parts:

1. **Match** — A regex or wildcard pattern applied to the request URL (the path portion by default). Capturing groups become `{R:1}`, `{R:2}`, etc.
2. **Conditions** — Optional additional checks: server variables (`{HTTP_HOST}`, `{HTTPS}`, `{REQUEST_URI}`), request headers, query strings. Conditions can be combined with AND or OR logic.
3. **Action** — What to do when the match (and all conditions) succeed:
   - **Redirect** — Return a 301/302/307/308 to the client. The client makes a new request. The client sees the new URL in its address bar. Cacheable for 301/308; appropriate for canonical URL changes.
   - **Rewrite** — Silently substitute the URL that IIS continues processing internally. The client never knows; its address bar does not change. Appropriate for path normalization, reverse proxying, and routing legacy paths to new handlers.
   - **Custom Response** — Return a fixed status code (e.g., 403 Forbidden) without touching the application.
   - **None** — Stop rule processing (break out of a rule group).

**Inbound rules** operate on the incoming request URL, before any handler processes it. This is where you do redirects, rewrites, and routing.

**Outbound rules** operate on the response — specifically on response headers and body content. They let you rewrite `Location` headers (for proxied sites where the backend emits absolute URLs that leak internal hostnames) or patch hyperlinks in HTML. Outbound rewriting is expensive — it buffers the entire response body — and should be used sparingly.

**Rewrite maps** are lookup tables: a named dictionary of key-value pairs you can reference inside rules with `{RewriteMap:keyExpression}`. Useful for maintaining a flat redirect table (old slug → new slug) without writing a separate rule per entry.

### Server variables available in conditions

URL Rewrite exposes the full IIS server variable set as condition inputs. The most commonly used:

| Variable | What it contains |
|---|---|
| `{HTTP_HOST}` | The `Host` request header value (may include port) |
| `{HTTPS}` | `"on"` if the connection is TLS, `"off"` otherwise |
| `{REQUEST_URI}` | Full path + query string as received |
| `{QUERY_STRING}` | Query string without the `?` |
| `{REMOTE_ADDR}` | Client IP address |
| `{HTTP_X_FORWARDED_FOR}` | Original client IP behind a proxy/load balancer |
| `{R:0}` | The full matched string from the URL match pattern |
| `{R:1}`, `{R:2}` | Captured groups from the URL match pattern |
| `{C:1}`, `{C:2}` | Captured groups from the last matched condition |

---

## The workflow (copy this)

### Part A — Enable and test Windows Authentication

**1. Install the Windows Authentication role service.**
In Server Manager: `Manage > Add Roles and Features > Web Server (IIS) > Security > Windows Authentication`. On a developer machine running IIS Express, Windows auth is available but you must enable it in the project's `launchSettings.json` and `web.config` — IIS Express has its own feature flags.

**2. Disable Anonymous Authentication on the target application.**
In IIS Manager, select your site or application node. Open `Authentication`. Set `Anonymous Authentication` to **Disabled**. Set `Windows Authentication` to **Enabled**. Leave all other providers disabled unless you have a specific reason.

Equivalently in `web.config` (or `applicationHost.config` if you want site-level inheritance):

```xml
<system.webServer>
  <security>
    <authentication>
      <anonymousAuthentication enabled="false" />
      <windowsAuthentication enabled="true">
        <providers>
          <add value="Negotiate" />
          <add value="NTLM" />
        </providers>
      </windowsAuthentication>
    </authentication>
  </security>
</system.webServer>
```

List `Negotiate` before `NTLM` so Kerberos is attempted first; NTLM is the fallback.

**3. Configure your ASP.NET Core application to accept the Windows identity.**
In `Program.cs`:

```csharp
builder.Services.AddAuthentication(IISDefaults.AuthenticationScheme);
builder.Services.AddAuthorization();

// ...

app.UseAuthentication();
app.UseAuthorization();
```

Add `[Authorize]` to a controller action (or use `RequireAuthorization()` on an endpoint group). Without the `[Authorize]` attribute, ASP.NET Core won't even trigger the challenge — it will hand an anonymous request straight to your code.

**4. Verify the principal flows through.**
Add a temporary debug endpoint:

```csharp
app.MapGet("/whoami", (HttpContext ctx) =>
    Results.Ok(new {
        name = ctx.User.Identity?.Name,
        isAuthenticated = ctx.User.Identity?.IsAuthenticated,
        authType = ctx.User.Identity?.AuthenticationType
    }))
    .RequireAuthorization();
```

Navigate to `/whoami` in a browser on the same domain. You should see your domain username (`DOMAIN\yourname`), `isAuthenticated: true`, and `authType: "Negotiate"` or `"NTLM"`. If you see `null` or anonymous, backtrack to step 3 — the middleware chain is likely misconfigured.

**5. Add an authorization rule.**
Now that authentication works, restrict access to a specific AD group:

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("IntranetOnly", policy =>
        policy.RequireRole(@"DOMAIN\IntranetAppUsers"));
});
```

Apply: `[Authorize(Policy = "IntranetOnly")]`. Users not in that group receive a 403; users not authenticated at all receive a 401 (which triggers the browser to re-negotiate).

---

### Part B — Author a URL Rewrite ruleset

**6. Install the URL Rewrite module.**
Download from the IIS extensions page and run the installer. After installation, `URL Rewrite` appears as a feature icon in IIS Manager at the server, site, and application levels. The module adds `<rewrite>` support to `system.webServer` in `web.config`.

**7. Add the canonical host redirect.**
Enforce a single canonical hostname. This example redirects `www.example.com` to `example.com`:

```xml
<rewrite>
  <rules>
    <rule name="Canonical Host — strip www" stopProcessing="true">
      <match url="(.*)" />
      <conditions>
        <add input="{HTTP_HOST}" pattern="^www\.example\.com$" />
      </conditions>
      <action type="Redirect" url="https://example.com/{R:1}"
              redirectType="Permanent" />
    </rule>
  </rules>
</rewrite>
```

`stopProcessing="true"` means: once this rule fires, skip all remaining rules for this request. Always set this on redirect rules; otherwise later rules evaluate the *original* URL on a request that is already being redirected, which causes confusing behavior.

**8. Enforce HTTPS.**
Redirect any plain HTTP request to the HTTPS equivalent:

```xml
<rule name="Enforce HTTPS" stopProcessing="true">
  <match url="(.*)" />
  <conditions>
    <add input="{HTTPS}" pattern="^off$" />
  </conditions>
  <action type="Redirect" url="https://{HTTP_HOST}/{R:1}"
          redirectType="Permanent" />
</rule>
```

Note: include `{HTTP_HOST}` in the redirect target so the rule works for any hostname the site answers to. If you hardcode `example.com` here and also have the www-strip rule above, make sure the HTTPS rule runs *after* the www-strip — order matters.

**9. Rewrite a legacy path transparently.**
The old site had `/products/detail.aspx?id=42`. The new site expects `/catalog/items/42`. You want the old URL to keep working without a redirect (for internal tooling that can't be updated):

```xml
<rule name="Legacy product detail rewrite" stopProcessing="true">
  <match url="^products/detail\.aspx$" />
  <conditions>
    <add input="{QUERY_STRING}" pattern="^id=(\d+)$" />
  </conditions>
  <action type="Rewrite" url="/catalog/items/{C:1}" />
</rule>
```

`{C:1}` is the first capturing group from the *condition* match (the `(\d+)` in the query string pattern). `{R:1}` would be the first group from the URL match. Both are available simultaneously.

**10. Verify ordering and test each rule.**
In IIS Manager, open URL Rewrite > select your ruleset > use the **Test Pattern** button on each rule to verify the regex before deploying. Commit the `web.config` to source control and deploy. Test with `curl -I` to inspect the response headers without following redirects:

```bash
curl -I http://www.example.com/products/detail.aspx?id=42
# Expect: HTTP/1.1 301 Moved Permanently + Location: https://example.com/...
```

---

## Produce the artifact

A complete `web.config` `<system.webServer>` block combining both authentication configuration and a URL rewrite ruleset for an intranet ASP.NET Core app:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.webServer>

    <!-- ── Authentication ───────────────────────────────────────────── -->
    <security>
      <authentication>
        <!-- No anonymous access: every request must authenticate -->
        <anonymousAuthentication enabled="false" />

        <windowsAuthentication enabled="true">
          <!-- Negotiate tries Kerberos first, falls back to NTLM -->
          <providers>
            <add value="Negotiate" />
            <add value="NTLM" />
          </providers>
        </windowsAuthentication>

        <!-- Basic and Digest remain disabled -->
        <basicAuthentication enabled="false" />
        <digestAuthentication enabled="false" />
      </authentication>

      <!-- IP restriction: management endpoints only from internal subnet -->
      <!-- Requires "IP and Domain Restrictions" role service installed -->
      <!--
      <ipSecurity allowUnlisted="false">
        <add ipAddress="10.0.0.0" subnetMask="255.255.0.0" allowed="true" />
      </ipSecurity>
      -->
    </security>

    <!-- ── URL Rewrite ───────────────────────────────────────────────── -->
    <rewrite>
      <rules>

        <!-- Rule 1: Strip www — permanent redirect to apex domain.
             Fires when Host header matches www.example.com exactly.
             Client sees new URL; search engines update their indexes. -->
        <rule name="Canonical host — strip www" stopProcessing="true">
          <match url="(.*)" />
          <conditions logicalGrouping="MatchAll">
            <add input="{HTTP_HOST}" pattern="^www\.example\.com$" />
          </conditions>
          <action type="Redirect"
                  url="https://example.com/{R:1}"
                  redirectType="Permanent" />
        </rule>

        <!-- Rule 2: Enforce HTTPS — permanent redirect for any plain-HTTP request.
             Only fires when HTTPS server variable is "off".
             Must run AFTER the www-strip rule so we don't redirect to www over HTTPS. -->
        <rule name="Enforce HTTPS" stopProcessing="true">
          <match url="(.*)" />
          <conditions logicalGrouping="MatchAll">
            <add input="{HTTPS}" pattern="^off$" />
          </conditions>
          <action type="Redirect"
                  url="https://{HTTP_HOST}/{R:1}"
                  redirectType="Permanent" />
        </rule>

        <!-- Rule 3: Legacy product URL rewrite — transparent, no redirect.
             Old path: /products/detail.aspx?id=42
             New path: /catalog/items/42
             Client address bar does NOT change. Application sees new URL.
             {C:1} = first capture group from the condition (the numeric id). -->
        <rule name="Legacy product detail rewrite" stopProcessing="true">
          <match url="^products/detail\.aspx$" />
          <conditions logicalGrouping="MatchAll">
            <add input="{QUERY_STRING}" pattern="^id=(\d+)$" />
          </conditions>
          <action type="Rewrite" url="/catalog/items/{C:1}" />
        </rule>

        <!-- Rule 4: Redirect an entirely renamed section — permanent redirect.
             Old: /support/kb/ARTICLE-SLUG
             New: /help/articles/ARTICLE-SLUG
             {R:1} = the captured slug from the URL match. -->
        <rule name="Support KB redirect" stopProcessing="true">
          <match url="^support/kb/(.+)$" />
          <action type="Redirect"
                  url="/help/articles/{R:1}"
                  redirectType="Permanent" />
        </rule>

      </rules>

      <!-- Rewrite map: flat table of old slug → new slug.
           Reference inside a rule: {OldSlugs:{R:1}}
           Returns empty string when key not found (no match). -->
      <rewriteMaps>
        <rewriteMap name="OldSlugs">
          <add key="old-widget-name" value="new-widget-name" />
          <add key="legacy-product" value="current-product" />
        </rewriteMap>
      </rewriteMaps>
    </rewrite>

    <!-- ── ASP.NET Core Module (ANCM) ──────────────────────────────── -->
    <handlers>
      <add name="aspNetCore" path="*" verb="*"
           modules="AspNetCoreModuleV2" resourceType="Unspecified" />
    </handlers>
    <aspNetCore processPath="dotnet"
                arguments=".\MyIntranetApp.dll"
                stdoutLogEnabled="false"
                stdoutLogFile=".\logs\stdout"
                hostingModel="inprocess" />

  </system.webServer>
</configuration>
```

**What each numbered rule does, in plain English:**

| # | Type | Trigger | Effect |
|---|------|---------|--------|
| 1 | Redirect 301 | Host is `www.example.com` | Client is sent to `https://example.com/…`; address bar changes |
| 2 | Redirect 301 | Connection is plain HTTP | Client is sent to HTTPS equivalent; address bar changes |
| 3 | Rewrite | Path is `/products/detail.aspx` and `id=\d+` query | IIS silently substitutes `/catalog/items/{id}`; client never knows |
| 4 | Redirect 301 | Path starts with `/support/kb/` | Client is sent to `/help/articles/…`; address bar changes |

---

## Pitfalls

### Pitfall 1: Anonymous Authentication left enabled alongside Windows Authentication

**Symptom:** Your app works for everyone, even people not on the domain. `HttpContext.User.Identity.IsAuthenticated` is always `true` but `.Name` is empty or `null`.

**What happened:** IIS processes authentication modules in order and lets Anonymous Authentication win for any request that doesn't already carry a `Negotiate` token — which on the first request is everyone. The browser only presents credentials when IIS responds with `401 WWW-Authenticate: Negotiate`. With Anonymous enabled, IIS never sends that `401`, so the browser never negotiates.

**Fix:** Disable Anonymous Authentication entirely in the Authentication feature for this application. The first request will receive a `401`; the browser will negotiate; subsequent requests in the same session will carry the token automatically.

---

### Pitfall 2: The Kerberos double-hop problem

**Symptom:** Windows Authentication works fine — `User.Identity.Name` is correct — but when your application tries to call a downstream resource (SQL Server, a file share, another web service) using the authenticated user's identity, it gets an `Access Denied`. NTLM delegation works but Kerberos fails, or vice versa.

**What happened:** Kerberos tickets are issued by the domain controller for a specific target service. When the browser authenticates to IIS, the DC issues a ticket for the IIS SPN. When IIS tries to forward that identity to SQL Server, it needs a *new* ticket for the SQL SPN — but the original ticket cannot be re-used for this second hop (the "double-hop"). This is by design: Kerberos delegation requires explicit configuration.

**Fix options:**

- **Unconstrained delegation** (avoid in production): Marks the IIS service account as "trusted for delegation to any service." Dangerous — a compromised IIS server can impersonate any user to any service.
- **Constrained delegation (KCD)**: In Active Directory, configure the IIS service account to be trusted for delegation *only* to specific SPNs (e.g., `MSSQLSvc/sqlserver.example.com:1433`). This is the recommended approach. Set on the service account via ADUC (`msDS-AllowedToDelegateTo`) or PowerShell.
- **Resource-based constrained delegation (RBCD)**: Configured on the *target* resource (SQL Server's service account), not the IIS account. More flexible for cross-domain or where you don't control the IIS account's AD attributes.
- **Avoid impersonation entirely**: Use a dedicated service account (the app pool identity or a managed service account) to connect to SQL Server, and pass only the username (not the token) for audit/display purposes. This is the simplest and most common resolution for intranet apps.

---

### Pitfall 3: Rewrite rules creating redirect loops

**Symptom:** Browser reports `ERR_TOO_MANY_REDIRECTS`. The network tab shows 301 → 301 → 301 → ...

**What happened:** A rewrite rule's redirect target URL also matches the rule's own condition. Classic example: an HTTPS enforcement rule that does not check whether the current request is already HTTPS. Every request — including the HTTPS redirect target — triggers another redirect.

**Fix:** Always include a condition that excludes already-compliant requests. For the HTTPS rule: `<add input="{HTTPS}" pattern="^off$" />`. For the www-strip rule: check `{HTTP_HOST}` against the exact `www.` form, not a broader pattern. Use `curl -I --max-redirs 0` to see exactly what the first response is, then trace from there.

---

### Pitfall 4: Redirect vs. Rewrite confusion breaking the application

**Symptom:** A path the app expects to handle receives a redirect instead. The app sees a double request, or the POST body is lost because a 301 redirect downgrades POST to GET.

**What happened:** You used `Redirect` where you needed `Rewrite`, or you used `301` (permanent, cacheable, POST-to-GET) where you needed `308` (permanent, POST-preserving).

**Decision rule:**
- Use **Rewrite** when you want the substitution to be invisible. The application receives the rewritten URL; the client's address bar is unchanged. No round-trip.
- Use **Redirect 301** when you want the client (and search engines) to permanently update their bookmarks and caches.
- Use **Redirect 302** for temporary redirects (e.g., maintenance page) — not cached, not permanent.
- Use **Redirect 308** for permanent redirects that must preserve the HTTP method (e.g., a permanent redirect on a POST endpoint).

```mermaid
flowchart TD
    Q1{"Should the client's<br/>address bar change?"}
    Q1 -->|No, substitution must be invisible| Rewrite["Action: Rewrite"]
    Q1 -->|Yes, client should see the new URL| Q2{"Is this permanent?"}
    Q2 -->|No, temporary| R302["Action: Redirect 302"]
    Q2 -->|Yes, permanent| Q3{"Must the HTTP method<br/>be preserved (e.g. POST)?"}
    Q3 -->|Yes| R308["Action: Redirect 308"]
    Q3 -->|No, GET/HEAD is fine| R301["Action: Redirect 301"]
```
*The decision tree behind Pitfall 4 — pick the action by what the client and cache need to see, not by habit.*

---

### Pitfall 5: `{C:N}` vs `{R:N}` capture group confusion

**Symptom:** The rewrite action substitutes the wrong value — the path segment appears where the query string value should be, or vice versa.

**What happened:** `{R:N}` captures from the URL **match** pattern. `{C:N}` captures from the most recently matched **condition**. If your rule has both a URL match and a condition with capture groups, you need to be deliberate about which `{R:N}` or `{C:N}` you reference in the action.

**Fix:** In rules that capture from a condition (e.g., extracting the `id` from a query string), use `{C:1}`. In rules that capture from the URL match (e.g., extracting a path segment), use `{R:1}`. Add both to a test URL in the IIS Manager Test Pattern dialog before deploying.

---

### Pitfall 6: Anonymous user identity vs. pool identity for file access

**Symptom:** Static files return `403 Forbidden` even though Anonymous Authentication is enabled and there are no authorization rules blocking them.

**What happened:** IIS serves static files by impersonating the *anonymous user* (`IUSR` by default) and checking NTFS permissions. If `IUSR` does not have read access to the content directory, the request fails — even though the app pool identity (e.g., `IIS AppPool\MyApp`) does.

**Fix option A:** Grant `IUSR` read permission on the content directory.

**Fix option B:** Change Anonymous Authentication to "Connect as Application Pool Identity" so IIS uses the pool account for file checks instead. This simplifies permission management — you only need to grant the pool account access — but it means anonymous file requests run with a more privileged identity, which is a security tradeoff to make deliberately.

---

### Pitfall 7: Outbound rewrite buffering breaking streaming responses

**Symptom:** An SSE (Server-Sent Events) or chunked streaming endpoint stops streaming and delivers the entire response at once, defeating its purpose.

**What happened:** Outbound rewrite rules force IIS to buffer the entire response before scanning it for matches. Streaming and buffering are fundamentally incompatible.

**Fix:** Use `preCondition` attributes on outbound rules to exclude streaming responses. The built-in `IsHTML` precondition limits outbound rules to `text/html` responses. For streaming endpoints specifically, add a custom precondition that excludes `text/event-stream` content type, or disable outbound rules entirely for that application.

---

## Terms used

**Anonymous Authentication**
The IIS authentication mode that accepts any request and assigns it the anonymous user identity (`IUSR` by default). The catch-all when no other authentication module claims the request.

**Windows Authentication (Negotiate)**
An IIS authentication scheme that performs a multi-round challenge-response negotiation using Kerberos or NTLM. No password crosses the wire. Produces a `WindowsIdentity` attached to the request.

**NTLM**
NT LAN Manager — a challenge-response authentication protocol that works without a domain controller at call time. Does not support credential delegation (no double-hop). Fallback when Kerberos is unavailable.

**Kerberos**
A ticket-based authentication protocol backed by a domain controller. Supports constrained credential delegation. Requires a correctly registered Service Principal Name (SPN) on the IIS service account.

**SPN (Service Principal Name)**
A unique name registered in Active Directory for a service instance. Kerberos uses it to locate the correct key for ticket encryption. Incorrectly or missing SPNs cause Kerberos to fail silently and fall back to NTLM.

**Double-hop**
The scenario where an authenticated identity needs to be forwarded from IIS to a second backend service (e.g., SQL Server). Requires Kerberos constrained delegation; NTLM cannot do it.

**Constrained Delegation (KCD)**
An Active Directory configuration allowing one service account to impersonate users, but only to a specific, pre-approved list of target service SPNs.

**Anonymous User (`IUSR`)**
The Windows account IIS impersonates when handling requests under Anonymous Authentication. Used for NTFS file system access checks on static content. Distinct from the application pool identity.

**Application Pool Identity**
The Windows security principal the worker process (`w3wp.exe`) runs as. Determines the process's access to system resources. Can be used for anonymous file access when configured explicitly.

**URL Rewrite**
A separately installed IIS module that intercepts requests (and optionally responses) and applies regex-based transformations to URLs before further processing.

**Inbound Rule**
A URL Rewrite rule applied to the incoming request URL, before any handler processes it.

**Outbound Rule**
A URL Rewrite rule applied to the response headers or body, after the handler generates a response. Requires response buffering.

**Redirect (URL Rewrite action)**
Sends an HTTP 3xx response to the client, causing the client to make a new request to the target URL. The client's address bar updates. Can be permanent (301/308) or temporary (302/307).

**Rewrite (URL Rewrite action)**
Silently substitutes the URL that IIS continues processing. The client never sees the substitution; its address bar remains unchanged. No additional network round-trip.

**`{R:N}`**
A back-reference to the Nth capturing group in the URL match pattern of a URL Rewrite rule.

**`{C:N}`**
A back-reference to the Nth capturing group in the most recently matched condition within a URL Rewrite rule.

**`stopProcessing`**
A URL Rewrite rule attribute. When `true`, no subsequent rules in the ruleset are evaluated after this rule fires, regardless of whether the action was a redirect or a rewrite.

**Rewrite Map**
A named key-value lookup table defined in the URL Rewrite configuration. Referenced inside rules to perform table-driven substitutions without writing one rule per entry.

**IP and Domain Restrictions**
An IIS role service that allows or denies requests based on the client's IP address or reverse-resolved hostname, evaluated before authentication.

**Authorization Rules (`<authorization>`)**
IIS configuration (also a Web.config section) that allows or denies authenticated identities by username, role, or HTTP verb, evaluated after authentication.

---

## Going deeper

**IIS documentation (Microsoft Learn):** The authoritative reference for the `<authentication>`, `<authorization>`, and `<rewrite>` configuration schemas. Always check here for current defaults and any changes introduced in newer Windows Server releases.

**URL Rewrite module documentation (IIS.net):** Covers the full server-variable reference, rewrite map syntax, outbound rule preconditions, and the ARR (Application Request Routing) integration that extends URL Rewrite into a full reverse-proxy and load-balancing layer.

**Kerberos and Active Directory delegation:** Microsoft's Kerberos documentation (in the Windows Server identity articles) explains SPN registration (`setspn`), delegation types, and how to diagnose Kerberos failures with `klist` and network captures. For production deployments with delegation, this reading is non-negotiable.

**Claims-based identity and OWIN/ASP.NET Core middleware:** Once you're comfortable with IIS-level Windows auth, study how ASP.NET Core's authentication middleware transforms the `WindowsIdentity` into a `ClaimsPrincipal` with role claims — and how you can augment those claims from your own data store (e.g., adding application roles beyond what AD groups provide).

**Next rung — L09: Logging, Diagnostics, and Failed Request Tracing:** Now that you can shape and authenticate requests at the edge, you need to be able to diagnose what happened when something goes wrong. L09 covers IIS access logs, HTTP substatus codes (the signal hidden inside every `500`), Failed Request Tracing (FREB), and where ASP.NET Core writes its own startup diagnostics — so you can move from guessing to evidence-based debugging.
