# TLS, Certificates, SNI, and HTTPS the Right Way
> **Trust is not automatic**: a certificate is a signed claim about identity; IIS is just the lockbox that holds it and presents it — every other decision happens at the OS and network layers underneath.

**Tier:** Advanced  ·  **Lesson handle:** Bind a certificate to an HTTPS site using SNI so it coexists with another TLS site on the same IP, force HTTP-to-HTTPS redirect with HSTS, then validate the deployed configuration with an external TLS scanner and explain every finding; describe your zero-downtime rotation procedure.

---

## Intuition

Imagine your server is a concierge desk at a large hotel. Every guest (browser) walks in and says "I need to speak with someone from room 443." The problem is that *hundreds* of guests arrive at the same front door, and each is looking for a different guest by name — `api.example.com`, `shop.example.com`, `admin.example.com` — but the door only has one number on it: port 443.

Before Server Name Indication (SNI) existed, the concierge had to pick *one* set of credentials (one certificate) to show every guest the moment they walked in, before the guest had even said their name. That forced operators to put every hostname in a single certificate (a Subject Alternative Name list) or give each site its own IP address.

SNI changed the game. Now, as soon as the guest walks in — before the TLS handshake completes — they whisper their destination name in plaintext. The concierge hears it, reaches into the right drawer, pulls out the matching certificate, and the handshake proceeds with the right identity. One IP, many sites, each with its own certificate.

Everything else in this lesson flows from that single idea: TLS is a handshake protocol that happens *before* HTTP, which means IIS must pick the certificate before it knows anything about the HTTP request. SNI is the mechanism that lets it pick correctly.

---

## What's Actually Happening

### The handshake, layer by layer

When a client connects to port 443, the sequence is:

1. **TCP three-way handshake** — just bytes flowing; IIS's kernel-mode driver (HTTP.sys) accepts the connection.
2. **TLS ClientHello** — the client advertises its supported TLS versions, cipher suites, and — crucially — the **SNI extension** (`server_name`). This extension carries the hostname in plaintext. HTTP.sys reads it here, before any encryption has been established.
3. **Certificate selection** — HTTP.sys consults the binding table built from IIS's site bindings. It matches the SNI hostname to a binding and retrieves the associated certificate from the Windows certificate store.
4. **TLS ServerHello + Certificate** — HTTP.sys sends the selected certificate to the client and negotiates a cipher suite.
5. **Key exchange and session keys** — depending on the negotiated cipher suite (ECDHE, etc.), both sides derive symmetric session keys.
6. **HTTP request/response** — only now does the actual HTTP traffic flow, encrypted inside the TLS tunnel.

IIS itself is largely a passenger for steps 1–5. The heavy lifting happens in **HTTP.sys** (kernel mode) and **Schannel** (the Windows TLS implementation in `schannel.dll`). This is why TLS protocol versions and cipher suites are *not* configured in IIS Manager — they are configured at the Windows/Schannel level, and every application that uses Schannel inherits those settings.

```mermaid
sequenceDiagram
    participant Client
    participant HTTPsys as HTTP.sys
    participant Schannel
    participant Store as Cert Store (LocalMachine\My)

    Client->>HTTPsys: TCP connect, port 443
    Client->>HTTPsys: TLS ClientHello (SNI: shop.example.com)
    HTTPsys->>HTTPsys: Match SNI hostname against binding table
    HTTPsys->>Store: Look up certificate by thumbprint for this binding
    Store->>HTTPsys: Certificate + private key handle
    HTTPsys->>Schannel: Negotiate cipher suite, present certificate
    Schannel->>Client: ServerHello + Certificate
    Client->>Schannel: Key exchange
    Note over Client,Schannel: Symmetric session keys derived
    Client->>HTTPsys: HTTP request (now encrypted)
```
*Certificate selection happens before any HTTP bytes exist — SNI is what makes that selection hostname-aware.*

### The Windows certificate store

Windows maintains a hierarchical store of certificates. The relevant locations for IIS server certificates are:

- **Local Machine \ Personal** (`Cert:\LocalMachine\My`) — this is where IIS looks. Your server certificate with its private key must live here.
- **Local Machine \ Trusted Root Certification Authorities** — root CA certificates that the OS trusts when validating outbound connections or client certificates.
- **Local Machine \ Intermediate Certification Authorities** — intermediate CA certificates used to complete the chain presented to clients.

When you import a certificate for IIS, you are importing it (with private key, typically from a `.pfx` file) into the Local Machine Personal store. The private key is protected by ACLs; the application pool identity that IIS runs as must have read access to it, which IIS Manager handles automatically when you bind a certificate through the UI.

### IIS binding table and SNI flag

In IIS, each site has one or more **bindings** defined by the tuple: `{protocol, IP address, port, hostname}`. For HTTPS with SNI, the binding looks like:

```
protocol:  https
IP:        *   (or a specific IP)
port:      443
hostname:  shop.example.com   ← SNI match target
```

Crucially, when you set a hostname in an HTTPS binding, IIS Manager asks you whether to **require SNI**. When SNI is required, HTTP.sys will *only* select this certificate when the client sends a matching SNI extension. A client that does not send SNI at all will not match this binding (it falls back to the default, or gets an error). Modern browsers all send SNI; requiring it is safe for public-facing sites today.

Under the hood, HTTP.sys registers each binding using `netsh http add sslcert`. You can inspect the live binding table with:

```powershell
netsh http show sslcert
```

Each entry shows the certificate hash, the application ID (IIS's GUID), and the SNI flag. This is the ground truth — what HTTP.sys will actually use, regardless of what IIS Manager displays. A single entry for an SNI binding looks like:

```
Hostname:port                : shop.example.com:443
Certificate Hash              : a909502dd82ae41433e6f83886b00d4277a32a7
Application ID                : {4dc3e181-e14b-4a21-b022-59fc669b0914}
Certificate Store Name        : My
Enable Session ID Reuse       : Enabled
SNI enabled                   : true
```

If `SNI enabled` reads `false` here for a binding you expect to share an IP with other sites, that binding will act as a fallback for any client that does not send SNI — check "Require Server Name Indication" in the binding dialog.

### The certificate chain and trust

A server certificate is almost never self-signed. It is issued by an intermediate CA, which is signed by a root CA. The root CA is what the client's OS trusts. When IIS presents a certificate, it should present the **full chain** — leaf + all intermediates — so the client can validate the chain without having to fetch intermediates separately. Missing intermediates are one of the most common causes of "not trusted" errors that only appear in some clients (e.g., mobile browsers that do not cache intermediates).

IIS assembles the chain automatically by looking up intermediates in the Local Machine certificate stores. If your intermediate is not installed, the chain will be incomplete. Always install intermediate certificates in **Local Machine \ Intermediate Certification Authorities**, not in Personal.

### Schannel: the OS-level TLS knobs

Protocol versions (TLS 1.0, 1.1, 1.2, 1.3) and cipher suites are controlled by Schannel, configured in the Windows Registry under:

```
HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL
```

and for cipher suite ordering:

```
HKLM\SOFTWARE\Policies\Microsoft\Cryptography\Configuration\SSL\00010002
```

Because this is OS-wide, disabling TLS 1.0 in Schannel disables it for *every* application on the machine — IIS, SQL Server, WinRM, everything. This is intentional: it is a single authoritative policy point. Tools like **IIS Crypto** (a free GUI by Nartac Software) write these registry keys for you and let you apply a named policy (e.g., "Best Practices") rather than editing the registry by hand.

**Do not treat specific recommendations in this lesson as gospel.** The cipher suite landscape evolves continuously as weaknesses are discovered. Treat "what should I enable?" as a question you answer by consulting current guidance from:
- Mozilla SSL Configuration Generator (`ssl-config.mozilla.org`)
- SSL Labs / Qualys documentation
- NIST SP 800-52 (US federal guidance)
- Your organization's security policy

The architectural lesson is: *know where the knob is and what it affects*. Leave the specific values to current authoritative sources.

### HSTS: making the redirect stick

HTTP Strict Transport Security (HSTS) is an HTTP response header that instructs the browser to *never* send a plain HTTP request to this origin again for a specified duration. Once a browser has seen an HSTS header for `shop.example.com` with `max-age=31536000`, it will internally redirect `http://shop.example.com/anything` to `https://shop.example.com/anything` *before sending a network request* — the HTTP redirect never even leaves the browser. This defeats SSL-stripping attacks and eliminates the unencrypted first request that a traditional server-side redirect leaves open.

HSTS with `includeSubDomains` extends the policy to all subdomains. `preload` signals that you consent to the domain being added to browser preload lists (built into the browser binary), which provides protection even on first visit, before any HSTS header has been seen. Preload is a serious, hard-to-reverse commitment — do not add it lightly.

### Centralized Certificate Store for farms

When you run a web farm (multiple IIS servers behind a load balancer), managing certificates on each node separately is error-prone. IIS supports a **Centralized Certificate Store (CCS)**, a UNC share from which all nodes load certificates. Certificates are named with the exact hostname they serve (e.g., `shop.example.com.pfx`) and all nodes read from the share, eliminating per-node manual imports. CCS is configured at the server level in IIS Manager under "Centralized Certificates" in the feature view.

---

## The Workflow (copy this)

This procedure binds two TLS sites to one IP using SNI, enforces HTTPS with HSTS, and validates the result. Do this on a test machine or staging environment first.

### Prerequisites

- Two hostnames resolving to the same server IP: `site-a.example.com` and `site-b.example.com`.
- Two certificates (or one SAN certificate covering both, but for SNI practice, use separate certificates) imported into **Local Machine \ Personal**.
- Both sites already created in IIS (see L01–L02) on port 80.

---

### Step 1: Import the certificates

If you have `.pfx` files:

```powershell
# Import site-a certificate with private key
$pwdA = Read-Host -AsSecureString "PFX password for site-a"
Import-PfxCertificate -FilePath "C:\certs\site-a.pfx" `
    -CertStoreLocation Cert:\LocalMachine\My `
    -Password $pwdA

# Repeat for site-b
$pwdB = Read-Host -AsSecureString "PFX password for site-b"
Import-PfxCertificate -FilePath "C:\certs\site-b.pfx" `
    -CertStoreLocation Cert:\LocalMachine\My `
    -Password $pwdB
```

Verify both appear:

```powershell
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter
```

Note the thumbprint for each certificate — you will need them.

---

### Step 2: Add HTTPS bindings with SNI in IIS Manager

**For site-a:**

1. Open IIS Manager. Select **site-a** in the tree.
2. In the Actions pane, click **Bindings…** then **Add…**
3. Set:
   - **Type:** https
   - **IP address:** All Unassigned (or your specific IP)
   - **Port:** 443
   - **Host name:** `site-a.example.com`
   - Check **Require Server Name Indication**
   - **SSL certificate:** select the site-a certificate from the dropdown
4. Click **OK**.

**For site-b:** repeat, entering `site-b.example.com` and selecting the site-b certificate.

Both sites now share port 443 on the same IP. HTTP.sys distinguishes them by SNI.

---

### Step 3: Verify the binding table

```powershell
netsh http show sslcert | findstr /i "site-a site-b hostname"
```

You should see two entries, one per hostname. If only one appears, the second binding did not register — check the IIS Manager UI for errors and ensure both certificates are in `Cert:\LocalMachine\My`.

---

### Step 4: Force HTTP to HTTPS with a redirect

The cleanest way in IIS is a URL Rewrite rule at the site level (requires the URL Rewrite module from L08 territory, but it is almost always installed). Add to each site's `web.config`:

```xml
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="Force HTTPS" stopProcessing="true">
          <match url="(.*)" />
          <conditions>
            <add input="{HTTPS}" pattern="^OFF$" />
          </conditions>
          <action type="Redirect"
                  url="https://{HTTP_HOST}/{R:1}"
                  redirectType="Permanent" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

This redirects any plain HTTP request to the HTTPS equivalent using a 301. The `{HTTP_HOST}` server variable preserves the original hostname, so `http://site-a.example.com/path` becomes `https://site-a.example.com/path`.

---

### Step 5: Add HSTS

HSTS is a response header. In IIS, add it via a custom header on the HTTPS site. In `web.config`, inside `<system.webServer>`:

```xml
<httpProtocol>
  <customHeaders>
    <add name="Strict-Transport-Security"
         value="max-age=31536000; includeSubDomains" />
  </customHeaders>
</httpProtocol>
```

**Important:** Only serve this header on HTTPS responses. The URL Rewrite rule above ensures that HTTP requests never reach the application, so this header will only be served after the redirect has already occurred — which is correct. Do not add this header to the HTTP (port 80) binding's response.

Start with a small `max-age` (e.g., `max-age=300` — five minutes) until you are confident the HTTPS configuration is stable. Ramp up to a year (`31536000`) only when everything is working correctly. Do not add `preload` until you are sure the domain and all its subdomains will be HTTPS-only permanently.

---

### Step 6: Validate with an external TLS scanner

Once DNS resolves and the site is reachable from the internet, run it through **SSL Labs** (Qualys):

```
https://www.ssllabs.com/ssltest/analyze.html?d=site-a.example.com
```

Walk through the report:

| Section | What to look for |
|---|---|
| **Certificate** | Valid chain, correct hostname, expiry date |
| **Protocol Support** | TLS 1.2 and 1.3 enabled; TLS 1.0 and 1.1 disabled |
| **Key Exchange** | Forward secrecy (ECDHE/DHE); no export-grade parameters |
| **Cipher Strength** | No RC4, no 3DES, no NULL; AEAD suites (GCM, ChaCha20) preferred |
| **HSTS** | Header present, `max-age` value shown |
| **Vulnerabilities** | BEAST, POODLE, DROWN, ROBOT, Heartbleed — all should be absent |

The overall grade (A, A+, B…) is a quick sanity check, but read the individual findings. An "A" grade with TLS 1.0 still enabled for legacy clients is a different risk posture than an "A+" with only modern protocols. Decide consciously; do not chase the grade without understanding why.

For internal sites not reachable from the internet, use **testssl.sh** (a shell script) or **SSLyze** (Python) run from a machine that can reach the server.

---

### Step 7: Harden protocol versions and cipher suites

Use **IIS Crypto** or write the registry keys directly. The principle:

- Disable: SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1 (check your legacy client matrix first)
- Enable: TLS 1.2, TLS 1.3
- Disable: RC4, DES, 3DES, export ciphers, NULL ciphers
- Enable: AES-GCM suites, ChaCha20-Poly1305, forward-secret key exchange

Consult the Mozilla SSL Configuration Generator for a current recommended cipher suite list for "Modern" or "Intermediate" compatibility. The generator outputs configuration for multiple server types; for Windows/Schannel, use the Schannel output or the IIS Crypto equivalent policy.

**After changing Schannel settings, you must restart the server or at minimum the HTTP service.** These changes take effect at the OS level, not the IIS application level:

```powershell
# Restart the HTTP service (restarts IIS worker processes)
net stop http /y
net start http
# Or restart the server
Restart-Computer
```

---

## Produce the Artifact

Below is the complete `web.config` snippet that handles the HTTPS redirect and HSTS header. Paste this into each site's `web.config` root `<configuration>` block. This is the deliverable you produce once per site:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>

    <!-- Force all HTTP traffic to HTTPS -->
    <rewrite>
      <rules>
        <rule name="Force HTTPS" enabled="true" stopProcessing="true">
          <match url="(.*)" />
          <conditions logicalGrouping="MatchAll">
            <add input="{HTTPS}" pattern="^OFF$" />
          </conditions>
          <action type="Redirect"
                  url="https://{HTTP_HOST}/{R:1}"
                  redirectType="Permanent" />
        </rule>
      </rules>
    </rewrite>

    <!-- HSTS: tell browsers to always use HTTPS for this origin -->
    <!-- Start with max-age=300 (5 minutes) until stable, then ramp up -->
    <httpProtocol>
      <customHeaders>
        <add name="Strict-Transport-Security"
             value="max-age=31536000; includeSubDomains" />
      </customHeaders>
    </httpProtocol>

  </system.webServer>
</configuration>
```

Checklist before calling this done:

- [ ] Both sites have HTTPS bindings with "Require Server Name Indication" checked
- [ ] `netsh http show sslcert` lists both hostnames
- [ ] Browsing `http://site-a.example.com` redirects to `https://site-a.example.com` (301)
- [ ] Browser padlock shows no warnings; certificate chain is complete
- [ ] SSL Labs report shows no critical findings
- [ ] HSTS header is present in HTTPS responses (check with `curl -I https://site-a.example.com`)
- [ ] IIS Crypto or equivalent applied and server restarted
- [ ] Expiry date logged; renewal reminder scheduled

---

## Zero-Downtime Certificate Rotation Procedure

Certificates expire. The goal is to replace the certificate without any moment of downtime or certificate error for visitors.

### The core principle

IIS bindings reference a certificate by thumbprint. When you install a new certificate and update the binding to point to it, HTTP.sys swaps to the new certificate for new connections while in-flight TLS sessions continue to completion. There is no need to stop IIS.

### Step-by-step rotation

**1. Obtain the new certificate before the old one expires.**
Work at least 30 days ahead. If you are using Let's Encrypt or another ACME provider with automation (e.g., `win-acme`), this step is automated.

**2. Import the new certificate into Local Machine \ Personal.**

```powershell
$pwd = Read-Host -AsSecureString "New certificate PFX password"
$newCert = Import-PfxCertificate -FilePath "C:\certs\site-a-new.pfx" `
    -CertStoreLocation Cert:\LocalMachine\My `
    -Password $pwd
$newCert.Thumbprint   # note this
```

**3. Update the IIS binding to use the new certificate.**

In IIS Manager:
- Open site-a → Bindings → select the HTTPS/443 binding → Edit
- Change the SSL certificate dropdown to the new certificate
- Click OK

Or via PowerShell (requires the WebAdministration module):

```powershell
# Get the site's existing HTTPS binding
$site = Get-WebSite -Name "site-a"
$binding = $site.Bindings.Collection | Where-Object { $_.Protocol -eq "https" }

# Update the certificate
$binding.AddSslCertificate($newCert.Thumbprint, "My")
```

**4. Verify the swap.**

```powershell
netsh http show sslcert | Select-String -Pattern "site-a.example.com" -Context 0,10
```

Confirm the certificate hash matches your new thumbprint.

**5. Test with a browser and SSL Labs before removing the old certificate.**

Do not remove the old certificate until you have confirmed the new one is serving correctly. Old TLS sessions (if any are still alive from the previous negotiation) use the session's already-negotiated keys — not the certificate — so this is safe.

**6. Remove the old certificate from the store.**

```powershell
# Substitute the old thumbprint
Remove-Item Cert:\LocalMachine\My\<OLD_THUMBPRINT>
```

**7. Update your expiry tracking system.** Set a reminder for 60–90 days before the new certificate expires.

### Automation note

For public-facing sites, strongly consider an ACME client that automates this entire loop. `win-acme` (formerly `letsencrypt-win-simple`) integrates with IIS and handles Let's Encrypt issuance, binding updates, and scheduled renewal via Windows Task Scheduler, making manual rotation largely unnecessary for sites that qualify. For privately-issued or EV certificates, the manual procedure above remains the standard approach.

---

## Pitfalls

### "Certificate not trusted" on mobile but fine on desktop

**Cause:** The intermediate CA certificate is missing from the chain you serve. Desktop browsers (especially Chrome on Windows) cache intermediates aggressively and fetch them via AIA (Authority Information Access) extension. Mobile browsers often do not.

**Fix:** Install all intermediate certificates in **Local Machine \ Intermediate Certification Authorities**. Run SSL Labs — it explicitly reports "Chain issues: Incomplete" if any intermediates are missing.

---

### Two HTTPS sites on the same port, one shows the wrong certificate

**Cause:** One binding does not have "Require Server Name Indication" checked, or you are testing with a tool or browser that does not send SNI.

**Fix:** Open IIS Manager → Bindings for the problematic site → Edit → confirm "Require Server Name Indication" is checked. In `netsh http show sslcert`, look for entries with `IP:port` format (without an SNI hostname) versus `hostname:port` format. An IP-based binding acts as a catch-all fallback.

---

### HTTP redirect loop

**Cause:** The HTTPS site also has the URL Rewrite HTTPS redirect rule, so HTTPS requests match the redirect rule and loop. Or the load balancer terminates TLS and forwards HTTP to IIS, making `{HTTPS}` always appear as OFF.

**Fix for load balancer termination:** Change the rewrite condition to check the `X-Forwarded-Proto` header instead:

```xml
<add input="{HTTP_X_FORWARDED_PROTO}" pattern="^http$" />
```

Only do this if you fully trust the upstream proxy (it must be within your own infrastructure).

---

### IIS Crypto changes had no effect

**Cause:** The server was not fully restarted. Schannel reads its configuration at boot or when the HTTP service restarts — changes to the registry are not picked up live.

**Fix:** Run `net stop http /y && net start http` or restart the server entirely.

---

### HSTS blocks access after certificate breaks

**Cause:** A browser that received a year-long HSTS header will refuse to make plain HTTP connections to the domain. If your certificate then becomes invalid (expired, wrong hostname, self-signed), the browser will show a hard error with no "proceed anyway" option.

**Fix prevention:** Always test HTTPS thoroughly before setting a long `max-age`. Use a short max-age (300–3600 seconds) during rollout. Only extend to a year when the configuration is stable and you have automated renewal in place.

---

### Private key access denied after certificate import

**Cause:** The application pool identity does not have read permission to the private key in the certificate store.

**Fix:** When binding a certificate through IIS Manager, it automatically grants the app pool identity read access to the private key. If you bind via `netsh` or PowerShell, grant access manually:

```powershell
# Grant app pool identity read access to the private key
# Substitute the pool identity (e.g., IIS AppPool\site-a)
$cert = Get-Item Cert:\LocalMachine\My\<THUMBPRINT>
$rsaKey = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($cert)
$keyPath = $rsaKey.Key.UniqueName
# Then use icacls on the key file, or use IIS Manager to rebind
```

The simpler path: always bind through IIS Manager or use the `WebAdministration` module, which handles the ACL automatically.

---

### Certificate works in browser but not in API-to-API calls

**Cause:** Server-to-server calls often use the system's certificate validation, which requires the full chain to be trusted in the Local Machine Trusted Root store of the *calling* machine. The calling machine may not trust your CA.

**Fix:** Install the root CA certificate in the calling machine's **Local Machine \ Trusted Root Certification Authorities** store. For internal PKI, this is typically distributed via Group Policy.

---

## Terms Used

**SNI (Server Name Indication)**
A TLS extension where the client includes the target hostname in the ClientHello message, sent before encryption is established. Enables the server to select the correct certificate for the connection.

**Schannel**
Microsoft's implementation of TLS/SSL, implemented in `schannel.dll`. It is the OS-level TLS engine that IIS, .NET, SQL Server, and other Windows components use. Protocol versions and cipher suites are configured here, not in IIS.

**HTTP.sys**
The Windows kernel-mode HTTP listener. It owns the socket, performs TLS negotiation using Schannel, and routes completed requests to the correct IIS application pool. The binding table that maps `{IP, port, hostname}` to a certificate lives in HTTP.sys.

**Certificate store**
A Windows OS facility for storing X.509 certificates and (optionally) private keys. IIS server certificates live in **Local Machine \ Personal** (`Cert:\LocalMachine\My`).

**Certificate chain**
The ordered sequence of certificates from the server's leaf certificate up through one or more intermediate CAs to a root CA trusted by the client. A broken or incomplete chain causes trust failures.

**PFX / PKCS#12**
A binary file format that bundles a certificate together with its private key (and optionally the certificate chain) into a single password-protected file. This is the standard import/export format for IIS server certificates.

**Thumbprint**
A SHA-1 (or SHA-256) hash of a certificate's DER-encoded bytes, used as a unique identifier within the certificate store. IIS bindings reference certificates by thumbprint, not by name.

**HSTS (HTTP Strict Transport Security)**
An HTTP response header (`Strict-Transport-Security`) that instructs browsers to use HTTPS exclusively for the specified duration. Prevents protocol downgrade attacks and unencrypted first requests.

**HSTS preload**
An opt-in mechanism where a domain is hardcoded into browser binaries as HTTPS-only. Provides first-visit protection before any HSTS header has been seen. Managed at hstspreload.org. Hard to reverse once submitted.

**Centralized Certificate Store (CCS)**
An IIS server farm feature that stores PFX files on a network share, named by hostname. All nodes load certificates from the share, eliminating per-node imports.

**Forward secrecy (Perfect Forward Secrecy / PFS)**
A property of key exchange algorithms (ECDHE, DHE) where each session uses a unique ephemeral key. Compromise of the server's long-term private key does not allow decryption of previously recorded sessions.

**AIA (Authority Information Access)**
An X.509 certificate extension that contains a URL where the issuing CA's certificate can be downloaded. Browsers use this to fetch missing intermediates. Relying on AIA rather than serving the full chain is fragile.

**IIS Crypto**
A third-party GUI tool (by Nartac Software) that writes Schannel registry keys to enable/disable protocol versions and cipher suites. Simplifies what would otherwise be tedious manual registry editing.

**win-acme**
An open-source Windows ACME client that automates Let's Encrypt certificate issuance and IIS binding updates, with scheduled renewal via Windows Task Scheduler.

**SSL Labs / Qualys SSL Test**
A widely used external service that performs a comprehensive TLS configuration analysis of a publicly reachable HTTPS endpoint and assigns a grade. The definitive external validation tool for public sites.

---

## Going Deeper

**Immediate next steps:**

- Run testssl.sh or SSLyze against your staging site before it is public — these are scriptable and can be wired into a CI pipeline.
- Read the Mozilla SSL Configuration Generator's explanation of "Modern" vs "Intermediate" compatibility levels. Understand the trade-off: modern suites drop old clients; intermediate retains broader compatibility. Know which one applies to your audience.
- If you are on a web farm, set up Centralized Certificate Store now, before you have a dozen nodes to update manually.
- Explore `win-acme` for any site using publicly trusted certificates — automated renewal eliminates an entire category of production incident.

**The Schannel registry path:** `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols` — open this in `regedit` after an IIS Crypto change and read what it wrote. Understanding the registry representation makes you independent of any GUI tool.

**Client certificate authentication** is a natural extension of everything in this lesson: instead of the server proving its identity to the client, the client proves its identity to the server using a certificate. IIS supports this via `<access sslFlags="SslRequireCert" />`. It is the strongest form of authentication IIS can perform at the transport layer — and it is the conceptual bridge to L08, where you examine authentication and authorization in the HTTP pipeline, including Windows Authentication, Kerberos, and where the IIS edge ends and the application begins.

---

*Next lesson → **L08: Authentication, Authorization, and URL Rewrite** — positioning authentication at the server edge, shaping URLs before they reach app code, and understanding the Kerberos double-hop trap.*
