# Performance, Hardening, and Production Architecture
> **Own the whole stack**: Take a working IIS deployment and turn it into a defensible, reproducible production baseline — cached, compressed, rate-limited, stripped of attack surface, and deployable to a second node without touching a GUI.

**Tier:** Master  ·  **Lesson handle:** Take a working app and produce a documented production baseline: enable appropriate caching/compression, set request-filtering and rate limits, strip unused modules and identifying headers, enforce least-privilege pool identity, and capture the entire configuration as text that can be redeployed identically to a second node in a farm; defend each choice as performance, availability, or security.

---

## Intuition

Imagine a restaurant that seats a hundred diners. If the kitchen prepares one plate at a time, burns the lights on unused stations all night, broadcasts its menu prices over a loudspeaker, and keeps no written recipes — the chef is the only person who can reproduce any dish, and one fire inspector can shut the whole thing down. You would never run a restaurant that way. Yet most IIS deployments shipped straight from Visual Studio's "Publish" wizard look exactly like that.

Production IIS architecture is the written recipe book. It means:

- **Caching and compression** — serve food that is already plated where possible; compress everything that fits in a smaller box before it leaves the kitchen.
- **Pool sizing and web gardens** — add cooks proportional to the work, not randomly; know when more cooks cause collisions rather than speed.
- **Request filtering and rate limits** — a door policy: check tickets before anyone reaches the kitchen at all.
- **Attack-surface reduction** — turn off the stations that are not in use, remove the sign that says what oven brand you use, run every cook under the minimum clearance needed for their job.
- **Shared configuration and farms** — the written recipe book that lets a second kitchen open tomorrow morning and serve the same menu.

Each choice is not a checkbox exercise. Every knob you touch should be motivated by one of three words: **performance**, **availability**, or **security**. If you cannot say which one, you should not touch the knob.

---

## What's Actually Happening

### HTTP.sys and the Kernel-Mode Cache

Before a request even reaches a worker process, it passes through HTTP.sys — the kernel-mode driver that owns every TCP socket bound to HTTP on Windows. HTTP.sys maintains its own response cache. When a cacheable response is stored there, subsequent identical requests are answered entirely in kernel mode: no context switch to user space, no IIS pipeline, no application code. The throughput improvement for heavily repeated static content is substantial.

The output cache that lives in the IIS pipeline (user mode) sits above HTTP.sys. It caches the result of executing a handler — useful for dynamic content that is stable for a short window, such as a page generated from a database that refreshes every thirty seconds.

Understanding which layer caches means understanding which layer you configure. Static file caching for large binaries should target HTTP.sys (kernel cache). Short-lived API responses should target the output cache. Dynamic content that must never be stale should bypass both.

### Compression: Static vs. Dynamic

IIS runs two distinct compression schemes:

- **Static compression** runs once per file and stores the compressed copy. Subsequent requests for the same file serve the cached compressed copy directly from the file system. CPU cost is paid once; bandwidth savings are permanent.
- **Dynamic compression** runs on every response for dynamic content. It trades CPU per request for bandwidth. The trade-off is favorable on a CPU-underloaded server sending large payloads to bandwidth-constrained clients; it is unfavorable on a CPU-saturated server under high concurrency.

Both use the `gzip` and `deflate` modules (`gzip.dll`, `deflate.dll`) and can also support Brotli (`br`) if the relevant extension is installed and the client advertises it. The compression level is a dial from 0 (no compression) to 9 (maximum) — higher means more CPU for marginally better compression. A moderate level (around 4–6) is almost always the right production default; verify against your workload.

### Application Pool Sizing and Web Gardens

A single-process application pool has one worker process (W3WP.exe). IIS can also run a **web garden**: multiple worker processes for the same pool, each handling a portion of requests. This sounds like free concurrency, but the economics are more complicated:

- **In-process ASP.NET Core** (the common modern case) is incompatible with web gardens because the .NET host lives inside the single W3WP process; you cannot split it across multiple W3WPs while maintaining coherent state.
- **Out-of-process ASP.NET Core** uses W3WP only as a reverse proxy to the Kestrel process. A web garden here means multiple proxies to the same Kestrel, which adds overhead without benefit.
- **Classic ASP / ASP.NET Framework** web gardens can distribute CPU-bound request processing across cores — but shared in-memory state (sessions, caches) breaks unless externalized.

The correct lever for modern .NET is almost always: one pool, one worker process, adequate CPU cores, and Kestrel managing its own thread pool. Reserve web gardens for legacy apps with a specific, measured need.

**Recycling** (covered in L3) is the scheduled restart of the worker process. In production, predictable recycling times matter: a 2 AM recycle on a server with West Coast users can hit peak load. Overlap-recycle (the default "overlapped recycle" behavior, where a new worker starts before the old one stops) reduces perceived downtime. If your app has a warm-up cost — loading caches, JIT compilation — configure **Application Initialization** so IIS pre-warms the new worker before routing traffic to it.

### Request Filtering and Dynamic IP Restriction

Request Filtering (`System.WebServer/security/requestFiltering`) is enforced before the request reaches any handler. It is the cheapest possible check — no application code runs. It can block:

- Requests with verbs your app does not use (block TRACE, OPTIONS globally if you do not need them)
- URLs exceeding a maximum length (defense against buffer-overflow scanning)
- Double-encoded sequences (common in path-traversal attacks)
- Specific file extensions (block `.config`, `.cs`, `.bak`, `.sql`, `.log`)
- Requests with payloads above a maximum content length (defense against large-body DoS)
- HTTP/1.0 requests if your app does not support them

**Dynamic IP Restriction** (`dynamicIpSecurity`) watches request rates per source IP and temporarily blocks addresses that exceed thresholds. It is not a replacement for a proper WAF, but it is built into IIS, costs nothing extra, and stops the most obvious enumeration and brute-force patterns at the server edge before a WAF is available.

### Attack Surface Reduction

IIS ships with many modules enabled by default. Each module that is loaded represents:

1. Code running in the request pipeline — a potential vulnerability surface.
2. A visible fingerprint — response headers that reveal what server you are.

The minimal set for a modern ASP.NET Core app behind ARR is far smaller than the default installation. Modules you almost certainly do not need on an app node: WebDAV, CGI, ISAPI Extensions (unless specifically required), SSI (Server Side Includes), and several authentication modules your app does not use.

**Server header suppression** — IIS emits a `Server: Microsoft-IIS/10.0` header by default. This tells an attacker exactly what to look for in the CVE database. Removing it does not make the server invisible, but it removes the free billboard.

**X-Powered-By** — set by ASP.NET itself and typically removed in the customHeaders section.

**X-AspNet-Version** — same removal treatment.

These removals are security through obscurity applied at a layer where it is nearly free and worth doing as part of a baseline.

### Least-Privilege Pool Identity

Each application pool runs as a Windows identity. The options, in decreasing privilege:

- `LocalSystem` — essentially Administrator; never use this.
- `NetworkService` — shared identity across pools; credentials bleed between sites if one is compromised.
- `LocalService` — similar problems.
- `ApplicationPoolIdentity` (the default since IIS 7.5) — a virtual account synthesized per pool, named `IIS AppPool\<PoolName>`. It has no rights beyond what is explicitly granted. This is the right default.
- **Custom managed service account or local account** — if the app needs a specific network identity for Kerberos delegation or database Windows auth, use a dedicated managed service account (gMSA) with only the permissions the app needs.

The principle: the pool identity should have read access to the site's content folder, write access only to folders the app explicitly writes to (logs, uploads), and no other rights. If the app is compromised, blast radius is bounded by what that identity can reach.

### Shared Configuration and Web Farms

A web farm is multiple IIS servers behind a load balancer serving the same application. To keep them identical:

**Shared Configuration** exports the IIS config (`applicationHost.config`, schema files) to a UNC share. Every node in the farm points its IIS installation at that share. A change on one node propagates to all. The encryption keys for secure sections (passwords in connection strings, etc.) must also be exported and installed on each node.

**Application Request Routing (ARR)** is the IIS module that turns an IIS server into a reverse proxy and load balancer. A dedicated ARR node (or NLB pair) receives incoming traffic and distributes it across the app nodes. ARR provides:

- Health probing (remove a node from rotation when it stops responding)
- Session affinity (pin a client to a node if the app needs it — but prefer stateless apps)
- Server farm management via a GUI or PowerShell

For a simple two-node farm, ARR on a separate IIS instance fronting two app nodes is a common and inexpensive starting point. For larger deployments, a dedicated hardware or software load balancer (Windows NLB, Azure Load Balancer, nginx, HAProxy) is more appropriate.

**Content replication** — shared config handles IIS configuration, but application binaries and static assets must also be identical on all nodes. Options: a UNC share for the site root (simple but creates a dependency), DFSR (Distributed File System Replication) for active-active replication, or a CI/CD pipeline that deploys to each node.

### Configuration as Text

Everything described above lives in XML files:

- `%SystemRoot%\System32\inetsrv\config\applicationHost.config` — the machine-level IIS config
- `web.config` in each site or app root — application-level overrides and app-specific settings

The distributed configuration model (L5) means that a well-structured deployment can capture all site-specific settings in `web.config`, committing that file to source control alongside the application code. Machine-level settings (pool definitions, site bindings, module registration) are captured by exporting `applicationHost.config` — or better, scripted with PowerShell using the `WebAdministration` or `IISAdministration` modules so the configuration is expressed as imperative steps that are repeatable and reviewable.

A production deployment script should be able to take a bare Windows Server with IIS installed and reproduce the entire server configuration — pools, bindings, modules, security settings, compression, caching — without a human touching the GUI.

---

## The Workflow (Copy This)

The following procedure assumes you have a working IIS site hosting an ASP.NET Core application. Work through each phase in order; each phase can be verified independently before moving to the next.

**Phase 1 — Audit your starting point**

1. Open IIS Manager. In the Connections pane, select your server node.
2. Open **Modules**. Note every module listed. Cross-reference against the modules your application actually uses (see the "attack surface" table in the next section).
3. Open **Server Certificates** and verify you have a valid, non-expired TLS certificate.
4. Open your site's **Bindings** and confirm only HTTPS (443) is listed, or that HTTP (80) redirects to HTTPS.
5. At a PowerShell prompt, run `Get-WebConfiguration system.webServer/modules` to capture the full module list as text. Save this output — it is your before-state.

**Phase 2 — Enable compression**

1. In IIS Manager, select the server node and open **Compression**.
2. Check **Enable static content compression**. Set the compression level to a moderate value (verify current guidance for your IIS version). Set a minimum file size threshold — do not compress small files (the overhead exceeds the savings).
3. Check **Enable dynamic content compression** only if your app sends large, compressible dynamic responses (HTML, JSON) and your server is not CPU-saturated. Leave unchecked if in doubt; measure before enabling.
4. Confirm `gzip` and `deflate` modules are listed in the Modules pane. If you want Brotli, install and register the relevant extension.

**Phase 3 — Configure output caching**

1. Select your site in IIS Manager and open **Output Caching**.
2. Add rules for static assets (`*.css`, `*.js`, `*.png`, `*.woff2`, etc.) with a kernel-mode cache entry and an appropriate duration.
3. For dynamic responses that are stable for a short period, add rules with the output cache (user mode) and a short duration plus the appropriate cache-vary headers.
4. For anything that must not be cached (authenticated responses, anti-forgery tokens), ensure your application sets `Cache-Control: no-store` and that no IIS cache rule overrides it.

**Phase 4 — Set request limits and filtering**

1. Select your site, open **Request Filtering**.
2. On the **HTTP Verbs** tab, add an Allow list if your app uses only specific verbs (GET, POST, PUT, DELETE). Deny TRACE unconditionally.
3. On the **Request Limits** tab, set `maxAllowedContentLength` to the largest legitimate payload your app accepts (e.g., the max upload size). Set `maxUrl` and `maxQueryString` to values slightly above your app's largest legitimate values.
4. On the **File Name Extensions** tab, add Deny entries for `.config`, `.cs`, `.vb`, `.bak`, `.sql`, `.log`, `.json` (if not served directly), and any other extensions that should never be served.
5. Check **Allow double escaping: No** and **Allow high-bit characters** only if your app requires them.
6. Open **Dynamic IP Restrictions** (if the feature is installed). Enable **Deny based on the number of concurrent requests** and **Deny based on the number of requests over time**. Set thresholds appropriate to your expected traffic — start conservatively and raise them if legitimate traffic triggers blocks. Enable **Proxy mode** only if ARR or another proxy sits in front.

**Phase 5 — Harden headers and modules**

1. In your site's `web.config`, add the following to `<system.webServer>`:

```xml
<httpProtocol>
  <customHeaders>
    <remove name="X-Powered-By" />
    <remove name="X-AspNet-Version" />
    <add name="X-Content-Type-Options" value="nosniff" />
    <add name="X-Frame-Options" value="SAMEORIGIN" />
    <add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
  </customHeaders>
</httpProtocol>
<security>
  <requestFiltering removeServerHeader="true" />
</security>
```

2. Remove the `Server` header at the site level using `removeServerHeader="true"` (IIS 10 and later; verify your version supports this attribute).
3. In IIS Manager at the server level, open **Modules**. Remove any module your application does not use. Candidates for removal on a pure ASP.NET Core node:
   - `WebDAVModule`
   - `CgiModule`
   - `IsapiModule` / `IsapiFilterModule` (unless you have a specific ISAPI dependency)
   - `ServerSideIncludeModule`
   - Authentication modules not in use (e.g., `WindowsAuthenticationModule` if you use anonymous only, or vice versa)
4. After removing modules, test your application thoroughly — some modules have subtle side effects when present or absent.

**Phase 6 — Enforce least-privilege pool identity**

1. In IIS Manager, open **Application Pools**, select your pool, and open **Advanced Settings**.
2. Confirm **Identity** is set to `ApplicationPoolIdentity` (the default). If your app requires network resources or a specific Windows identity for database auth, configure a dedicated gMSA here instead.
3. Open Windows Explorer, navigate to your site's content root (e.g., `C:\inetpub\sites\myapp`).
4. Right-click, Properties, Security tab. Grant the `IIS AppPool\<PoolName>` identity **Read & Execute** on the content root.
5. If the application writes logs to a subfolder (e.g., `C:\inetpub\sites\myapp\logs`), grant **Modify** on that folder only. Do not grant Modify on the entire site root.
6. If the application writes to a separate temp or upload directory, grant Modify there. Nowhere else.
7. Verify by checking `icacls` output: `icacls "C:\inetpub\sites\myapp"` — confirm the AppPool identity appears with only the rights you intended.

**Phase 7 — Capture configuration as text**

1. At a PowerShell prompt (elevated):

```powershell
# Export the full applicationHost.config (machine-level IIS config)
$exportDir = "C:\iis-config-export"
New-Item -ItemType Directory -Force -Path $exportDir

Copy-Item "$env:SystemRoot\System32\inetsrv\config\applicationHost.config" `
          "$exportDir\applicationHost.config"

# Export the encryption keys used for secure config sections
& "$env:SystemRoot\System32\inetsrv\aspnet_regiis.exe" `
  -px "iisConfigurationKey" "$exportDir\iisConfigurationKey.xml" -pri
```

2. Commit `applicationHost.config` to a private repository (it contains sensitive paths and potentially hashed credentials — never a public repo). The encryption key export should be stored in a secrets vault, not source control.
3. Ensure your `web.config` is already in source control alongside your application code.
4. Write a PowerShell deployment script that:
   - Creates the application pool with the correct settings
   - Creates the site with the correct bindings
   - Sets the pool identity
   - Applies the request filtering and compression settings
   - Sets the correct file-system ACLs

A minimal skeleton of that script is the artifact produced in the next section.

**Phase 8 — Verify the baseline**

1. Use `curl -I https://yoursite.com/` and inspect the response headers. Confirm: no `Server` header, no `X-Powered-By`, `X-Content-Type-Options: nosniff` present.
2. Request a static asset (CSS/JS) and confirm the `Content-Encoding: gzip` header and appropriate `Cache-Control` header appear.
3. Send a request with a disallowed verb (`TRACE`) and confirm a 405 response is returned before reaching the application.
4. Request a blocked extension (`/web.config`) and confirm a 404 or 403 is returned.
5. Run a brief load test (e.g., with `wrk` or Azure Load Testing) and observe CPU and memory under your target request rate. Adjust dynamic compression and pool settings based on measurements.
6. Review the IIS logs (L9) for any unexpected 4xx or 5xx responses generated by your new filtering rules.

---

## Produce the Artifact

This is the deployment script skeleton. Fill in the capitalized placeholders for your environment. Keep this in source control; it is the authoritative description of your server's intended state.

```powershell
# deploy-iis-baseline.ps1
# Idempotent IIS baseline deployment script.
# Requires: Windows Server with IIS role installed (Web-Server, Web-Asp-Net45,
#   Web-Filtering, Web-Stat-Compression, Web-Dyn-Compression, Web-Http-Logging).
# Run as Administrator.

param(
    [string]$SiteName    = "MY-SITE",
    [string]$PoolName    = "MY-SITE-POOL",
    [string]$SitePath    = "C:\inetpub\sites\my-site",
    [string]$LogPath     = "C:\inetpub\sites\my-site\logs",
    [string]$BindingHost = "www.example.com",
    [string]$CertThumb   = "CERT_THUMBPRINT_HERE",
    [int]   $HttpsPort   = 443
)

Import-Module WebAdministration -ErrorAction Stop

# --- Application Pool -----------------------------------------------------------
if (-not (Test-Path "IIS:\AppPools\$PoolName")) {
    New-WebAppPool -Name $PoolName
}

Set-ItemProperty "IIS:\AppPools\$PoolName" -Name processModel.identityType -Value 4  # ApplicationPoolIdentity
Set-ItemProperty "IIS:\AppPools\$PoolName" -Name managedRuntimeVersion       -Value ""  # No managed runtime (ASP.NET Core)
Set-ItemProperty "IIS:\AppPools\$PoolName" -Name startMode                   -Value "AlwaysRunning"
Set-ItemProperty "IIS:\AppPools\$PoolName" -Name processModel.idleTimeout    -Value "00:00:00"  # Disable idle timeout

# Recycling: schedule for off-peak; disable random time recycling
Set-ItemProperty "IIS:\AppPools\$PoolName" -Name recycling.periodicRestart.time      -Value "02:00:00"
Set-ItemProperty "IIS:\AppPools\$PoolName" -Name recycling.periodicRestart.requests  -Value 0

# --- Site -----------------------------------------------------------------------
New-Item -ItemType Directory -Force -Path $SitePath | Out-Null
New-Item -ItemType Directory -Force -Path $LogPath  | Out-Null

if (-not (Test-Path "IIS:\Sites\$SiteName")) {
    New-Website -Name $SiteName -PhysicalPath $SitePath -Port $HttpsPort `
                -Ssl -HostHeader $BindingHost -ApplicationPool $PoolName
    # Bind the certificate
    $binding = Get-WebBinding -Name $SiteName -Protocol https
    $binding.AddSslCertificate($CertThumb, "My")
} else {
    Set-ItemProperty "IIS:\Sites\$SiteName" -Name physicalPath -Value $SitePath
}

# Disable HTTP (port 80) binding if present — enforce HTTPS only
Get-WebBinding -Name $SiteName -Protocol http | Remove-WebBinding

# --- File System ACLs -----------------------------------------------------------
$poolAccount = "IIS AppPool\$PoolName"

# Read on the site root
icacls $SitePath /grant "${poolAccount}:(OI)(CI)RX" /T | Out-Null

# Modify on the log directory only
icacls $LogPath /grant "${poolAccount}:(OI)(CI)M" | Out-Null

# --- Request Filtering ----------------------------------------------------------
$filterPath = "IIS:\Sites\$SiteName"

# Remove TRACE verb
Add-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/security/requestFiltering/verbs" `
    -Name "." -Value @{verb="TRACE"; allowed="false"}

# Block sensitive extensions
foreach ($ext in @(".config",".cs",".vb",".bak",".sql",".log",".ps1",".sh")) {
    Add-WebConfigurationProperty -PSPath $filterPath `
        -Filter "system.webServer/security/requestFiltering/fileExtensions" `
        -Name "." -Value @{fileExtension=$ext; allowed="false"}
}

# Request size limits — adjust MAX_CONTENT_LENGTH to your app's maximum upload size
Set-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/security/requestFiltering/requestLimits" `
    -Name maxAllowedContentLength -Value 10485760  # 10 MB — VERIFY FOR YOUR APP

Set-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/security/requestFiltering/requestLimits" `
    -Name maxUrl -Value 4096

Set-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/security/requestFiltering/requestLimits" `
    -Name maxQueryString -Value 2048

# Remove server header (IIS 10+)
Set-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/security/requestFiltering" `
    -Name removeServerHeader -Value $true

# --- Compression ----------------------------------------------------------------
# Static compression — enabled server-wide by default; verify level is moderate
Set-WebConfigurationProperty -PSPath "IIS:\" `
    -Filter "system.webServer/httpCompression" `
    -Name staticCompressionLevel -Value 5

# Dynamic compression — enable at site level; measure CPU impact
Set-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/urlCompression" `
    -Name doDynamicCompression -Value $true

# --- Logging --------------------------------------------------------------------
Set-WebConfigurationProperty -PSPath $filterPath `
    -Filter "system.webServer/httpLogging" `
    -Name dontLog -Value $false

Set-ItemProperty "IIS:\Sites\$SiteName" -Name logFile.directory -Value $LogPath
Set-ItemProperty "IIS:\Sites\$SiteName" -Name logFile.logFormat -Value "W3C"

# Log additional fields: time-taken, host header, x-forwarded-for (if behind ARR)
# Adjust W3C fields to match your monitoring pipeline

Write-Host "Baseline deployment complete. Verify with: curl -I https://$BindingHost/"
```

And the companion `web.config` security headers section (merge into your application's `web.config`):

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.webServer>

    <!-- Security headers -->
    <httpProtocol>
      <customHeaders>
        <remove name="X-Powered-By" />
        <remove name="X-AspNet-Version" />
        <add name="X-Content-Type-Options"            value="nosniff" />
        <add name="X-Frame-Options"                   value="SAMEORIGIN" />
        <add name="Referrer-Policy"                   value="strict-origin-when-cross-origin" />
        <add name="Permissions-Policy"                value="geolocation=(), microphone=(), camera=()" />
        <!-- Add Content-Security-Policy once you have mapped your sources -->
      </customHeaders>
    </httpProtocol>

    <!-- HTTPS redirect — requires HTTP Redirect feature installed -->
    <httpRedirect enabled="true" destination="https://www.example.com$REQUEST_URI"
                  httpResponseStatus="Permanent" />

    <!-- Static content cache control — IIS will still serve; browser caches -->
    <staticContent>
      <clientCache cacheControlMode="UseMaxAge"
                   cacheControlMaxAge="365.00:00:00" />
    </staticContent>

    <!-- Output cache rules for static assets -->
    <caching>
      <profiles>
        <add extension=".css"   policy="CacheUntilChange" kernelCachePolicy="CacheUntilChange" duration="1.00:00:00" />
        <add extension=".js"    policy="CacheUntilChange" kernelCachePolicy="CacheUntilChange" duration="1.00:00:00" />
        <add extension=".woff2" policy="CacheUntilChange" kernelCachePolicy="CacheUntilChange" duration="30.00:00:00" />
        <add extension=".png"   policy="CacheUntilChange" kernelCachePolicy="CacheUntilChange" duration="30.00:00:00" />
      </profiles>
    </caching>

    <!-- Compression -->
    <urlCompression doStaticCompression="true" doDynamicCompression="true" />

  </system.webServer>
</configuration>
```

---

## Pitfalls

**Pitfall 1 — Enabling dynamic compression on a CPU-bound server**

Dynamic compression trades CPU for bandwidth. On a server already running at high CPU utilization, turning it on makes response times worse, not better. Always measure CPU before and after enabling dynamic compression under representative load. If CPU headroom is thin, disable it or restrict it to specific MIME types.

*Fix:* Use the `<dynamicTypes>` element in `httpCompression` to limit dynamic compression to only the MIME types that benefit most (typically `application/json`, `text/html`, `text/plain`) and exclude types that are already compressed (`image/*`, `video/*`, `application/zip`).

---

**Pitfall 2 — Web garden with in-process ASP.NET Core**

Setting `maxWorkerProcesses` greater than 1 on a pool hosting an in-process ASP.NET Core app silently breaks the app. IIS will start multiple W3WP processes, but only one will actually host the Kestrel server. Requests routed to the others will fail with 502 or 503.

*Fix:* Always keep `maxWorkerProcesses = 1` for in-process ANCM. If you need horizontal scale, add nodes to a farm — do not add processes to a single pool.

---

**Pitfall 3 — Request filtering blocking legitimate traffic after deployment**

Adding `maxAllowedContentLength` or extension blocks without knowing your app's actual request patterns will block real users. A common example: setting `maxAllowedContentLength` to 1 MB and then discovering your app allows profile photo uploads up to 5 MB.

*Fix:* Before setting limits, examine your IIS logs (L9) for the actual range of `cs-bytes` and `cs-uri-stem` values. Set your limits to a comfortable margin above the observed maximum, not an arbitrary round number.

---

**Pitfall 4 — Removing modules that have silent dependencies**

The Windows Authentication module is an obvious candidate to remove if your app uses anonymous auth. But if your app uses Integrated Windows Authentication for even one endpoint (an admin health check, a legacy page), removing the module causes a silent 401 on that endpoint.

*Fix:* Audit module dependencies by reading the app's `web.config` for `<authentication mode="Windows">` and `<location>` blocks, and by running a full integration test suite after removing each module. Remove one module at a time, test, then proceed.

---

**Pitfall 5 — Shared configuration with mismatched encryption keys**

When you set up shared configuration and export it to a UNC share, the encryption key used for `<machineKey>` and secure config sections must be identical on every node. If a node re-generates its key (e.g., after a re-image), it can no longer decrypt the shared config and silently fails to apply any changes.

*Fix:* After adding each new node to a shared-config farm, verify it is reading the config by making a benign change (e.g., toggling a log field) and confirming the change appears on the new node. Treat the encryption key export as critical infrastructure — store it in a secrets vault with the same rigor as a TLS private key.

---

**Pitfall 6 — Capturing applicationHost.config without redacting secrets**

`applicationHost.config` in its raw form may contain hashed or encrypted credentials (pool identity passwords, virtual directory credentials). Committing it to a shared or public repository exposes those secrets.

*Fix:* Use IIS's **Export Configuration** wizard or `aspnet_regiis` to produce a version of the config with secure sections encrypted under the exported key. Store that key in a vault. Alternatively, replace hardcoded credentials with references to environment variables or Windows Credential Manager and document the substitution in your deployment script.

---

**Pitfall 7 — Ignoring the `removeServerHeader` IIS version requirement**

The `removeServerHeader` attribute on `requestFiltering` was introduced in IIS 10. On older IIS versions, setting it has no effect — and may silently fail without error. Administrators who deploy the same `web.config` to a mixed-version fleet get inconsistent header suppression.

*Fix:* Check your IIS version first. On older versions, use an `HttpModule` or `URLScan` (legacy) to strip the server header, or use ARR at the edge to rewrite it. Verify the header suppression is working with `curl -I` against each node individually after deployment.

---

**Pitfall 8 — Applying the hardening baseline without regression testing**

A hardening sweep that removes modules, tightens request limits, and locks down the file system in a single deployment is a recipe for a multi-cause outage when something breaks. Every change you made is a potential cause, and you have removed your ability to isolate which one.

*Fix:* Apply changes in phases (as the workflow above does) and run a smoke test after each phase. Keep the phases small enough that any regression points clearly to its cause. Use IIS's Failed Request Tracing (L9) to diagnose any unexpected 4xx or 5xx responses before declaring a phase complete.

---

## Terms Used

**HTTP.sys**
The Windows kernel-mode driver that owns HTTP and HTTPS endpoints on the machine. It processes incoming TCP connections before any user-mode IIS code runs, and it maintains a kernel-mode response cache for eligible responses.

**Static compression**
IIS compression that runs once per static file and caches the compressed result. CPU cost is paid at first request; all subsequent requests are served from the compressed cache.

**Dynamic compression**
IIS compression applied per-response to dynamically generated content. CPU cost is paid on every request. Best suited to large, compressible responses on CPU-underloaded servers.

**Output cache**
A user-mode IIS cache that stores the result of executing a handler pipeline (including application code). Configured by extension, URL pattern, or vary headers. Distinct from the kernel-mode HTTP.sys cache.

**Web garden**
An application pool configuration with more than one worker process (`maxWorkerProcesses > 1`). Each process handles a portion of requests independently. Incompatible with in-process ASP.NET Core hosting.

**Application Initialization**
An IIS feature that sends warm-up requests to a new worker process before it receives production traffic, eliminating cold-start latency for users who happen to arrive after a recycle.

**Request Filtering**
An IIS module (`System.WebServer/security/requestFiltering`) that enforces rules on incoming requests — verb allowlists, extension blocklists, URL and payload length limits — before any handler executes.

**Dynamic IP Restriction**
An IIS module that monitors request rates per source IP address and temporarily blocks IPs that exceed configured thresholds. A lightweight, built-in defense against enumeration and brute-force attacks.

**ApplicationPoolIdentity**
A virtual Windows account synthesized per application pool, named `IIS AppPool\<PoolName>`. It has no inherent privileges beyond what is explicitly granted, making it the preferred least-privilege pool identity.

**gMSA (Group Managed Service Account)**
A Windows managed service account that supports automatic password rotation and can be used as a pool identity for apps that need a specific network identity (e.g., for Kerberos delegation or database Windows authentication).

**Shared Configuration**
An IIS feature that exports `applicationHost.config` to a UNC path and configures all nodes in a farm to read from that path. Changes made on one node propagate to all nodes automatically.

**Application Request Routing (ARR)**
An IIS module that turns an IIS instance into a reverse proxy and load balancer. Used to distribute incoming requests across a web farm, with health probing and optional session affinity.

**removeServerHeader**
An attribute on the `requestFiltering` element (IIS 10+) that suppresses the `Server: Microsoft-IIS/x.x` response header, removing the free billboard that identifies the server software to potential attackers.

**icacls**
A Windows command-line tool for inspecting and setting file system access control lists. The canonical way to verify that an AppPool identity has exactly the rights intended on the content and log directories.

---

## Going Deeper

You have now touched every layer of IIS from kernel-mode cache to farm-level configuration. The natural next frontier depends on what you are shipping:

- **Windows NLB and ARR in depth** — Microsoft's documentation on ARR Server Farms covers health probes, server weighting, and disk-based caching in the ARR proxy layer, which adds a third caching tier above what IIS does per-node.
- **IIS and Azure** — If your farm eventually needs to scale beyond what a fixed server count can provide, Azure App Service is IIS in a managed wrapper. Understanding what App Service exposes (and hides) from the concepts in this guide is the bridge from on-premises IIS to cloud hosting.
- **Web Application Firewall** — Dynamic IP Restriction is a first line. A real WAF (Azure WAF, AWS WAF, Cloudflare, or a hardware appliance) sits in front of ARR and handles OWASP rule sets, bot management, and geographic filtering at a depth that IIS cannot match alone.
- **Observability at scale** — At multiple nodes, per-file IIS logs become unwieldy. The next step is centralizing logs to a SIEM or log aggregator (Elastic, Splunk, Azure Monitor), parsing the W3C format, and building dashboards that surface the substatus codes and time-taken distributions you learned to read in L9.
- **Infrastructure as Code** — The PowerShell script in this lesson is a manual IIS baseline. The production evolution is Desired State Configuration (DSC) with the `xWebAdministration` or `WebAdministrationDsc` modules, which turn the same intents into idempotent, drift-detecting resources that a configuration management system (Chef, Ansible, Azure Automation State Configuration) can enforce continuously.

You have reached the end of the IIS guide. The arc from L1's first hosted site to this production baseline is exactly the arc from "IIS as a magic Publish target" to "IIS as a deliberate, auditable, reproducible infrastructure decision." The reader who has worked all ten rungs can look at any IIS server, read its configuration as text, explain every active choice, and harden or farm it from first principles.
