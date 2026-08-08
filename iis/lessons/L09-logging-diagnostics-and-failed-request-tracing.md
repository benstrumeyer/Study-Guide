# Logging, Diagnostics, and Failed Request Tracing
> **Read the evidence, not the tea leaves**: IIS gives you a complete paper trail from kernel to handler — learn to read it before you guess.

**Tier:** Expert  ·  **Lesson handle:** Reproduce a failing request, then use status/substatus codes plus a targeted Failed Request Tracing rule to pinpoint exactly which pipeline stage or module caused it; for an ASP.NET Core app, capture and read ANCM startup diagnostics; produce a written root-cause from the evidence.

---

## Intuition

Think of IIS as an airport with multiple security checkpoints. A passenger (HTTP request) enters at the front door (HTTP.sys), gets a boarding pass (the connection is accepted), then passes through a sequence of gates — customs, security, boarding — before reaching their gate (your application code). If the passenger never arrives, you need to know which checkpoint turned them away, and why.

Without logging, you are standing at the departure gate saying "someone didn't board, but I don't know who or why." With IIS access logs you can say "a request arrived." With substatus codes you can say "it was rejected at gate 3." With Failed Request Tracing you can say "gate 3 is the URL Authorization module, and it rejected it because the user was not in the Managers role, at 14:03:22.417, after 12 ms of processing."

The entire diagnostic system is layered:

- **HTTP.sys** captures the very first record of a connection, before IIS even sees it.
- **IIS W3C logs** record what IIS decided about the request — status, substatus, time-taken, bytes sent.
- **Event Log / ETW** captures structured warnings and errors from IIS service components.
- **Failed Request Tracing (FReT)** captures a full, timestamped trace of every module event for a specific failing request.
- **ANCM stdout / debug logs** capture what the ASP.NET Core Module saw when your application process started (or failed to start).
- **Application logs** (written by your code) capture what happened inside the process.

Each layer answers a different question. Experienced IIS operators develop an instinct for which layer to reach for first. This lesson teaches that instinct.

---

## What's Actually Happening

### W3C Access Logs

IIS writes one log line per completed request in the W3C Extended Log File Format. By default these files live at `%SystemDrive%\inetpub\logs\LogFiles\W3SVC<site-id>\`. Each site gets its own numbered subdirectory; the site ID appears in IIS Manager under the site's Advanced Settings.

Each log line is a space-delimited record. The fields present depend on what you have enabled in the Logging feature page. The defaults cover the most common fields — date, time, client IP, method, URI stem, query string, status, substatus, win32 status, time-taken — but for serious forensics you should also enable:

- `cs(User-Agent)` — which client software made the request
- `cs(Referer)` — useful for tracing redirects
- `cs(Host)` — the Host header the client sent; critical on multi-site servers
- `cs-username` — the authenticated Windows identity (empty for anonymous)
- `sc-bytes` and `cs-bytes` — response and request body sizes for detecting truncated transfers
- `X-Forwarded-For` (as a custom field) — the real client IP when a load balancer is in front

A W3C log header looks like this:

```
#Software: Microsoft Internet Information Services 10.0
#Version: 1.0
#Date: 2024-03-15 00:00:00
#Fields: date time s-ip cs-method cs-uri-stem cs-uri-query s-port cs-username c-ip cs(User-Agent) sc-status sc-substatus sc-win32-status time-taken
```

Every field after `#Fields:` appears in the same positional order in every data line. Parse them left-to-right. `sc-status` is the HTTP status code; `sc-substatus` refines it; `sc-win32-status` is the Windows error code that caused the response (0 means no OS error).

**Log rotation** is controlled by the "Log File Rollover" setting — by default IIS rolls to a new file daily (at midnight UTC). For high-traffic servers, roll by size instead, or use both. Old log files are never automatically deleted by IIS; you need a scheduled task, a log-management agent, or a retention policy enforced by your operations tooling.

**Log buffering** is on by default: IIS holds log entries in memory and flushes periodically. In a crash scenario you can lose the last few entries. You can disable buffering (at a performance cost) or flush manually with `netsh http flush logbuffer`.

### HTTP.sys Logging

HTTP.sys operates below IIS. It is the kernel-mode listener that accepts TCP connections and parses the HTTP protocol framing. HTTP.sys has its own logging facility (enabled separately via `netsh http set iplisten` and `netsh http add urlacl`), but in practice the important signal from HTTP.sys surfaces as:

- **Event Log entries** in the System event log under source `HTTP` — particularly useful for TLS handshake failures, connection resets, and malformed requests that IIS never processes.
- **Win32 status codes** in the IIS log (`sc-win32-status`). A non-zero value here means the OS saw an error delivering the response — for example, `64` means the client disconnected before the response was fully sent (a common cosmetic error from aggressive connection pooling or load balancer health checks).

Do not confuse "HTTP.sys logging" with "IIS logging." They are separate subsystems. For most production forensics, IIS W3C logs plus the Event Log cover what you need. Raw HTTP.sys logging is mainly useful when debugging very low-level connectivity issues.

### Status and Substatus Codes

The HTTP status code tells you the broad outcome. The IIS substatus code tells you *which specific condition within that status* applied. The substatus is IIS's addition — it does not appear on the wire to the client.

**401.x — Authentication failures**

| Substatus | Meaning |
|-----------|---------|
| 401.1 | Logon failed — credentials were provided but Windows rejected them |
| 401.2 | Logon failed due to server configuration — the auth method negotiation failed |
| 401.3 | Unauthorized due to ACL on resource — the authenticated user lacks NTFS permission |
| 401.4 | Authorization failed by filter — an ISAPI filter rejected the request |
| 401.5 | Authorization failed by ISAPI/CGI application |

**403.x — Forbidden**

| Substatus | Meaning |
|-----------|---------|
| 403.4 | SSL required — client sent HTTP to an HTTPS endpoint |
| 403.6 | IP address rejected |
| 403.7 | Client certificate required |
| 403.14 | Directory browsing denied |
| 403.18 | Cannot execute request from that application pool |
| 403.501–503 | Dynamic IP Restriction triggered |

**500.x — Server errors**

| Substatus | Meaning |
|-----------|---------|
| 500.0 | Module or ISAPI error |
| 500.11 | Application is shutting down on the web server |
| 500.12 | Application is busy restarting |
| 500.13 | Web server is too busy |
| 500.19 | Configuration error — the web.config itself is malformed or has a locked section |
| 500.21 | Module not recognized — a handler or module referenced in web.config doesn't exist |
| 500.30 | ANCM In-Process start failure |
| 500.31 | ANCM Failed to Find Native Dependencies |
| 500.32 | ANCM Failed to Load dll |
| 500.33 | ANCM Request Handler Load Failure |
| 500.34 | ANCM Mixed Hosting Models Not Supported |
| 500.35 | ANCM Multiple In-Process Applications in same Process |
| 500.36 | ANCM Out-Of-Process Handler Load Failure |
| 500.37 | ANCM Failed to Start Within Startup Time Limit |
| 500.38 | ANCM Application DLL Not Found |

**The 500.19 trap** deserves special mention. It always means something is wrong with `web.config`. Common causes: a `<section>` is locked at the server level and your app is trying to override it (fix: unlock the section in `applicationHost.config` or remove the override); a module referenced by name doesn't exist on this server; invalid XML. The detailed error page shown to local browsers will identify the offending element.

**The 500.30–500.38 family** are all ANCM codes. If you see any of these, your ASP.NET Core app failed to start. The substatus tells you at which stage ANCM gave up. Turn to ANCM diagnostics immediately (covered below).

### Failed Request Tracing (FReT)

FReT is IIS's most powerful built-in diagnostic tool and is criminally underused. When enabled for a site and triggered by a matching rule, IIS writes an XML file for every matching request. That XML contains a timestamped event for every point in the IIS pipeline that the request touched: every module's begin/end events, the handler execution, authentication, authorization, response sending. Each event includes the elapsed time since request start.

FReT output is an XML file with an associated XSLT stylesheet. Opening the XML in Internet Explorer (or any XSLT-capable viewer) renders a human-readable timeline. Alternatively you can read the raw XML; the structure is straightforward. A single event in the `<EventList>` looks like this:

```xml
<Event>
  <Timestamp>2024-03-15T14:03:22.417</Timestamp>
  <Data Name="ModuleName">UrlAuthorizationModule</Data>
  <Data Name="Notification">AUTHORIZE_REQUEST</Data>
  <Data Name="EventName">MODULE_SET_RESPONSE_ERROR_STATUS</Data>
  <Data Name="HttpStatus">401</Data>
  <Data Name="HttpReason">Unauthorized</Data>
  <Data Name="HttpSubStatus">2</Data>
  <Data Name="ErrorCode">0</Data>
  <Data Name="ConfigExceptionInfo"></Data>
</Event>
```

That single `<Event>` is the smoking gun the workflow below asks you to find: it names the exact module (`UrlAuthorizationModule`), the exact status/substatus (`401.2`), and the millisecond it happened.

The trace file location is configured per site: by default `%SystemDrive%\inetpub\logs\FailedReqLogFiles\W3SVC<site-id>\`. Each request that triggers the rule gets its own file, named `fr<request-number>.xml`.

**FReT rules** define what to capture. A rule has three parts:

1. **URL pattern** — which URLs to trace (e.g., `*` for all, `/api/orders` for a specific path)
2. **Status code conditions** — which response codes trigger saving the trace (e.g., `500`, `401-403`, `*`)
3. **Providers** — which pipeline components to include in the trace (WWW Server, ASP.NET, ISAPI Extension, etc.)

Critically: FReT captures the trace for *every matching request* but only *writes the file to disk* if the status code condition is met. This means you can safely enable FReT with `500` status code conditions on production servers with moderate traffic — the per-request overhead is low, and you only pay the disk I/O cost for requests that actually fail.

For troubleshooting a specific issue, be precise:

- To catch all server errors: status `500-599`
- To catch auth failures: status `401,403`
- To catch everything (use briefly): status `*`

### ETW and the Windows Event Log

IIS emits structured events to the Windows Event Log under:

- **Application** log — IIS service events, application pool recycling, crash/death notifications
- **System** log — HTTP.sys events, TLS errors, network-level issues
- **Microsoft-IIS-Configuration/Operational** log — configuration read/write events (useful when debugging why a config change didn't take effect)

The most important Application log events for day-to-day operations:

- **5117** — Worker process startup succeeded
- **5002** — Worker process failure, application pool disabled (too many rapid crashes)
- **5021** — Rapid fail protection triggered (the pool is disabled)

For ASP.NET Core specifically, ANCM writes to the Application log with source **IIS AspNetCore Module**. These events appear before the app even returns a status code. Check here first when a site returns a 500.3x.

ETW (Event Tracing for Windows) provides a more detailed real-time feed. Tools like `logman`, `PerfView`, or `wevtutil` can subscribe to IIS ETW providers. This level of tracing is mainly needed for performance profiling or diagnosing intermittent failures that are hard to reproduce. For most diagnostics, the Event Log is sufficient.

### ANCM Diagnostics for ASP.NET Core

When an ASP.NET Core application fails to start, IIS returns a 500.3x page and ANCM writes to the Windows Application Event Log. But you can also enable two additional diagnostic modes that provide far richer information:

**1. ANCM stdout log**

Set `stdoutLogEnabled="true"` and `stdoutLogFile` in your `web.config`:

```xml
<aspNetCore processPath="dotnet"
            arguments=".\MyApp.dll"
            stdoutLogEnabled="true"
            stdoutLogFile=".\logs\stdout"
            hostingModel="inprocess">
```

When enabled, ANCM redirects the process's stdout to a log file. The filename gets a timestamp and process ID appended automatically (e.g., `stdout_20240315_140322_1234.log`). You will see the full startup output of your application — including any unhandled exceptions thrown before the server is listening.

**Critical**: the `logs\` directory must exist before the app starts, and the application pool identity must have write permission to it. ANCM will not create the directory. If the directory is missing, the startup log silently fails and you get no output.

**2. ANCM Enhanced Diagnostic Logs**

Newer versions of ANCM support a `debugLevel` attribute that causes ANCM itself to write a detailed log about what it is doing during startup — finding the process path, launching the process, waiting for the port handshake, and so on. The attribute values range from `TRACE` (most verbose) down to `ERROR`. The log file path is specified in `debugFile`:

```xml
<aspNetCore processPath="dotnet"
            arguments=".\MyApp.dll"
            stdoutLogEnabled="false"
            hostingModel="inprocess"
            >
  <handlerSettings>
    <handlerSetting name="debugFile" value=".\logs\ancm_debug.log" />
    <handlerSetting name="debugLevel" value="FILE,TRACE" />
  </handlerSettings>
</aspNetCore>
```

This log tells you what ANCM did, separate from what your application did. It is the right tool when you see a 500.37 (startup timeout) and you are not sure if the process even launched.

**Disable both logs in production** once you have the information you need. stdout capture has I/O overhead and fills disk if the app crashes in a loop. ANCM debug logs are verbose and not intended for continuous operation.

### Correlating IIS Logs with Application Logs

IIS logs and application logs are separate streams. To correlate them you need a shared identifier. IIS provides two mechanisms:

**1. The `X-Request-ID` header (custom logging)** — Your application can emit a correlation ID in a response header (e.g., `X-Correlation-Id: <guid>`), and you configure IIS to log that custom response header. In the Logging feature page, use "Select Fields" and add a custom field pointing to the response header. Now every IIS log line carries the same ID your application logged internally.

**2. `s-computername` and timestamp matching** — In a pinch, you can correlate by timestamp. IIS logs are UTC by default; make sure your application logs are also UTC, or account for the offset. The `time-taken` field tells you the total request duration, so if your app logged an error at timestamp T, the IIS log entry will have a timestamp between T-minus-duration and T.

For ASP.NET Core specifically, the framework generates an `ActivityId` / trace ID that flows through the request. If you configure structured logging (Serilog, NLog, etc.) to include the trace ID, and configure IIS to capture `X-Trace-Id` as a custom field, you get a clean one-to-one join.

---

## The Workflow (Copy This)

This procedure assumes you have a failing request you can reproduce on demand.

**Step 1: Read the IIS log first**

1. Open IIS Manager, click the site, note its ID from the right panel (or from the site's path in the Connections tree).
2. Navigate to `%SystemDrive%\inetpub\logs\LogFiles\W3SVC<id>\`.
3. Open the most recent log file. The files are sorted by date in the filename.
4. Find the failing request line. Look at `sc-status` and `sc-substatus`. Write them down.
5. Look at `time-taken`. A large value (several seconds) suggests the app is running but slow or hanging. A small value (under 100 ms) suggests IIS rejected the request before it reached the app.
6. Look at `sc-win32-status`. A non-zero value means the OS threw an error — look up the Windows error code (e.g., `64` = `ERROR_NETNAME_DELETED` = client disconnected).

**Step 2: Check the Event Log**

1. Open Event Viewer. Navigate to Windows Logs > Application.
2. Filter by source `IIS-W3SVC-WP`, `ASP.NET`, `IIS AspNetCore Module`, or `IIS-APPHOSTSVC`.
3. Find events timestamped near your failing request. App pool crashes, recycling events, and ANCM startup failures all surface here.
4. Note any Event IDs and their descriptions.

**Step 3: Enable Failed Request Tracing**

1. In IIS Manager, click the site.
2. Open **Failed Request Tracing Rules** (under IIS section).
3. In the right panel, click **Edit Site Tracing** and check "Enable" to turn on tracing for this site. Set a maximum number of trace files (e.g., 50) to prevent disk exhaustion.
4. Click **Add** to add a rule:
   - URL: `*` (or narrow it to the specific path, e.g., `/api/orders/*`)
   - Status codes: enter the codes you saw in Step 1 (e.g., `500` or `401`)
   - Providers: select all (WWW Server, ASPNET, ISAPI Extension, CGI)
   - For WWW Server, expand and check all verbosity areas: Authentication, Security, Filter, StaticFile, CGI, Compression, Cache, RequestNotifications, Module, FastCGI, WebSocket, Rewrite, RequestRouting
5. Click OK and Finish.

**Step 4: Reproduce the failing request**

Make exactly the same request that fails. Use `curl`, Postman, or your browser — whatever matches the original failure scenario. If you are testing auth, make sure to use the same credentials or absence of credentials.

**Step 5: Open the FReT output**

1. Navigate to `%SystemDrive%\inetpub\logs\FailedReqLogFiles\W3SVC<id>\`.
2. Find the most recently created `.xml` file.
3. Open it in a browser (Internet Explorer or Edge in IE mode renders the XSLT stylesheet automatically, giving you a formatted timeline). Alternatively, open the raw XML and look for the `<EventList>` section.
4. Read top to bottom:
   - The **REQUEST** section at the top shows the full URL, method, and headers IIS received.
   - The **RESPONSE** section shows what IIS sent back.
   - The **EVENT** list shows every pipeline event in order, with millisecond offsets from request start.
   - Look for `MODULE_SET_RESPONSE_ERROR_STATUS` events — these are the smoking gun. They show which module set the error status code, and why.
   - Look for `AUTH_START`/`AUTH_END`, `AUTHORIZE_REQUEST`, `EXECUTE_REQUEST_HANDLER` events to understand which stage the request reached before being rejected.

**Step 6: For ASP.NET Core — check ANCM diagnostics**

If the substatus is in the 500.3x range:

1. Temporarily edit `web.config` to enable stdout logging:
   ```xml
   stdoutLogEnabled="true"
   stdoutLogFile=".\logs\stdout"
   ```
2. Create the `logs` directory manually: `md C:\inetpub\wwwroot\myapp\logs`
3. Grant the app pool identity write access: `icacls C:\inetpub\wwwroot\myapp\logs /grant "IIS AppPool\MyAppPool:(OI)(CI)W"`
4. Reproduce the failure.
5. Read the stdout log file (newest timestamp in the filename).
6. Disable stdout logging immediately after: set `stdoutLogEnabled="false"` and save.

**Step 7: Write your root-cause statement**

Before touching anything, write one paragraph:

> "At [time], a [METHOD] request to [URL] returned [status].[substatus] ([description]). The FReT trace shows the request reached the [ModuleName] module at [elapsed ms], which set the error status because [specific reason from the event detail]. The application/event log confirms [corroborating evidence]. The root cause is [X]. The fix is [Y]."

This practice forces you to be precise before you start changing things, and gives you a record of what you found.

---

## Produce the Artifact

Below is a diagnostic worksheet. Fill it in for any IIS failure before making changes.

```
=== IIS FAILURE DIAGNOSTIC WORKSHEET ===

Date/Time of incident (UTC): _______________
Site ID: _______________
Site name: _______________

--- IIS LOG FINDINGS ---
Log file path: _______________
Log line (paste here):
_______________

sc-status:      ___
sc-substatus:   ___
sc-win32-status: ___
time-taken (ms): ___
cs-username:    ___
c-ip:           ___
cs-method:      ___
cs-uri-stem:    ___

Substatus description: _______________

--- EVENT LOG FINDINGS ---
Relevant event IDs and sources:
_______________
Event text (paste summary):
_______________

--- FReT TRACE FINDINGS ---
Trace file path: _______________
Module that set error status: _______________
Event name: _______________
Elapsed at error (ms): _______________
Error detail text from trace:
_______________

--- ANCM DIAGNOSTICS (if 500.3x) ---
stdoutLogEnabled: yes / no
stdout log path: _______________
Relevant lines from stdout log:
_______________
ANCM Event Log entry:
_______________

--- ROOT CAUSE STATEMENT ---
At [TIME], a [METHOD] request to [URL] returned [STATUS.SUBSTATUS].
The FReT trace shows [MODULE] set the error because [REASON].
The Event Log [confirms / contradicts / adds] that [DETAIL].
Root cause: _______________
Fix: _______________

--- VERIFICATION ---
After applying fix, reproduce the request.
New sc-status: ___  New sc-substatus: ___
FReT no longer triggered: yes / no
```

### Worked Example: Debugging a 500.19

**Scenario**: You deploy a new ASP.NET Core app that uses URL Rewrite rules in `web.config`. The site returns 500.19 immediately.

**Step 1 — IIS log**: `sc-status=500`, `sc-substatus=19`, `time-taken=2`. The tiny time-taken confirms IIS rejected the request before it reached the app.

**Step 2 — Event Log**: No ANCM events. This is not an app startup failure.

**Step 3/4/5 — FReT not needed yet**: 500.19 always means `web.config` itself couldn't be parsed or a section is locked. Open IIS Manager, click the site, and open the **Configuration Editor**. Or, on the server, browse to the failing URL directly — IIS shows a detailed 500.19 error page locally that identifies the offending section and the config file path.

**Root cause**: The `<rewrite>` section requires the URL Rewrite module to be installed. The server does not have it. The section is declared in `web.config` but IIS doesn't recognize it, so it treats it as an unknown locked section.

**Fix**: Install URL Rewrite Module from the IIS team's download page. Recycle the app pool. The 500.19 resolves.

### Worked Example: Debugging a 500.30 (ANCM In-Process Start Failure)

**Scenario**: A newly deployed ASP.NET Core app returns 500.30.

**Step 1 — IIS log**: `sc-status=500`, `sc-substatus=30`, `time-taken=5000`. Five seconds — ANCM waited for the app to start and gave up.

**Step 2 — Event Log**: Application log contains an IIS AspNetCore Module event: "Application '/LM/W3SVC/2/ROOT' with physical root 'C:\inetpub\apps\myapp\' failed to load clr and managed application. CLR worker thread exited without completing..."

**Step 3 — Enable stdout log**: Edit `web.config`, create `logs\` directory, grant permissions.

**Step 4 — Reproduce**: GET /

**Step 5 — Read stdout log**: The file contains:
```
Unhandled exception. System.IO.FileNotFoundException:
  Could not load file or assembly 'SomeLibrary, Version=2.0.0.0'.
  The system cannot find the file specified.
```

**Root cause**: The publish output is missing a dependency. Likely a project reference was not included in the publish profile, or a native library was not copied because `RuntimeIdentifier` was not set in the publish command.

**Fix**: Republish with `--self-contained false --runtime win-x64` (or appropriate RID), verify the output directory contains `SomeLibrary.dll`.

---

## Pitfalls

**Pitfall 1: Reading local error pages instead of logs**

IIS shows a detailed error page when you browse from the server itself, but a generic "500 Internal Server Error" to remote clients (by default). New operators get confused because the experience differs by location. Disable `<httpErrors errorMode="DetailedLocalOnly">` only temporarily in development — never in production. Use FReT instead; it captures detail without exposing it to clients.

**Fix**: Use FReT for remote-reproducible failures. Use `web.config` detailed errors only in local dev environments.

---

**Pitfall 2: forgetting that FReT writes files indefinitely**

If you set FReT to capture all requests (`*` status codes) on a busy server and forget to remove the rule, you will fill the disk. IIS has a maximum file count setting, but the default is high enough that a busy server can exhaust the limit — and disk space — overnight.

**Fix**: Always set a conservative max file count (50–100) when enabling FReT. Remove rules immediately after capturing the trace you need. Consider setting a reminder or using a monitoring alert on disk space on the log volume.

---

**Pitfall 3: stdout log directory doesn't exist**

You enable ANCM stdout logging, reproduce the failure, and find no stdout log file. The directory you specified in `stdoutLogFile` doesn't exist.

**Fix**: Create the directory manually before enabling stdout logging. ANCM will not create it. Also confirm the app pool identity has write access — use `icacls` to check.

---

**Pitfall 4: misreading time-taken as application time**

`time-taken` in the IIS log is the total time from when IIS received the first byte of the request to when it finished sending the last byte of the response. It is not the same as your application's execution time. It includes time-in-queue (if worker threads are saturated), module processing time, and response-sending time.

**Fix**: If you need to distinguish IIS overhead from application overhead, use FReT's per-event timestamps. Compare the elapsed time at `EXECUTE_REQUEST_HANDLER` begin vs. end — that interval is your application's processing time.

---

**Pitfall 5: searching the wrong log file**

IIS creates one log directory per site. If you have multiple sites and look at the wrong `W3SVC<id>` directory, you will not find your request. On servers with many sites this is a common source of confusion.

**Fix**: Always confirm the site ID in IIS Manager before looking for log files. The site ID is shown in the Advanced Settings dialog or in the Connections tree under the site name.

---

**Pitfall 6: UTC vs. local time mismatch**

IIS logs in UTC by default. Your event viewer shows local time. Your application logs may show local time. If you try to correlate across sources without accounting for the timezone offset, you will look at the wrong window.

**Fix**: Either configure all sources to log UTC, or keep a sticky note of your server's UTC offset on the investigation machine. The IIS Logging feature page has a "Use local time for file naming and rollover" option — keep this off (UTC) and just do the offset math.

---

**Pitfall 7: Leaving ANCM debug logging enabled**

The `debugLevel=FILE,TRACE` setting writes a verbose log for every request detail ANCM processes. It is extremely useful for startup failures but generates significant I/O and log volume if left on.

**Fix**: Remove or comment out the `<handlerSettings>` block in `web.config` as soon as you have captured the data you need. Treat it the same way you treat a debugger breakpoint — temporary by definition.

---

**Pitfall 8: Assuming the substatus is complete**

A `401.3` means the authenticated user lacks NTFS permission on the physical file. But which user? Anonymous requests run as `IUSR`; Windows-authenticated requests run as the domain user; the worker process identity doesn't matter for file ACL checks (the impersonation token is used). Getting the user identity wrong leads to granting permissions to the wrong account.

**Fix**: Check `cs-username` in the IIS log. If it shows a dash (`-`), the request was anonymous — the NTFS permission needs to allow `IUSR` (or `Everyone`). If it shows a domain account, that account needs the NTFS permission.

---

## Terms Used

**W3C Extended Log Format** — The standard text-based log format used by IIS, where each line represents one request and fields are space-separated and declared in a `#Fields:` header.

**sc-status** — The server-to-client HTTP status code (e.g., 200, 404, 500). The "sc-" prefix means "server to client."

**sc-substatus** — IIS's refinement of the HTTP status code. Not transmitted to the client; only appears in IIS logs and error pages. Pinpoints the specific condition within a status family.

**sc-win32-status** — The Windows OS error code associated with the response. Zero means no OS error. Non-zero values (like 64 for client disconnect) indicate OS-level problems.

**time-taken** — Total elapsed milliseconds from first request byte received to last response byte sent.

**HTTP.sys** — The kernel-mode HTTP listener that sits below IIS. Accepts TCP connections, parses HTTP framing, and hands off parsed requests to IIS worker processes.

**Failed Request Tracing (FReT)** — IIS's built-in per-request diagnostic trace system. Captures a timestamped event log for every pipeline stage a request passes through, written as XML.

**ANCM (ASP.NET Core Module)** — The native IIS module that hosts ASP.NET Core applications. Manages process lifecycle for both in-process and out-of-process hosting models.

**500.3x** — The family of ANCM-specific substatus codes, each indicating a different stage at which the ASP.NET Core hosting model failed to start.

**stdout log** — The file to which ANCM redirects the application process's standard output stream when `stdoutLogEnabled="true"` in `web.config`. Contains application startup output including unhandled startup exceptions.

**ETW (Event Tracing for Windows)** — A high-performance OS-level event tracing system. IIS publishes events to ETW providers; these can be captured in real time using tools like PerfView or logman.

**Log rollover** — The policy that controls when IIS closes the current log file and opens a new one. Can be time-based (daily, weekly) or size-based.

**FReT rule** — A configuration object on a site that specifies which URLs, which response status codes, and which pipeline providers to include in a Failed Request Trace.

**`MODULE_SET_RESPONSE_ERROR_STATUS`** — The FReT event name that indicates a module set an error response code. Finding this event in a trace tells you exactly which module and why.

**Application pool identity** — The Windows user account under which the worker process runs. Relevant to NTFS permissions (401.3), network access, and resource access.

**XSLT stylesheet** — The XML transformation file bundled with FReT output that renders the raw XML into a human-readable HTML timeline when opened in a browser.

---

## Going Deeper

**Continue with the IIS pipeline internals**: Read the official IIS documentation on Request Processing in IIS — specifically the module event lifecycle (RQ_BEGIN_REQUEST through RQ_END_REQUEST). Understanding the exact sequence of native and managed events helps you predict where in the FReT output to look for any given class of failure.

**Structured logging at scale**: FReT and W3C logs are file-based. On a server farm, centralizing logs into a system like Elasticsearch + Kibana, Azure Monitor, or Splunk lets you correlate failures across nodes, set alerts on substatus code patterns, and run queries across millions of requests. The field names map directly — `sc-status`, `sc-substatus`, and your custom correlation ID field become your primary query dimensions.

**Performance counters and Health Monitoring**: IIS exposes performance counters (`Web Service`, `ASP.NET Applications`, `W3SVC_W3WP`) that you can monitor with PerfMon or export to your metrics system. These provide the throughput and queue-depth signals that complement the per-request evidence from logs and FReT.

**Next — L10, Performance, Hardening, and Production Architecture**: You now know how to diagnose failures from evidence. The final lesson applies that knowledge to prevention — building a hardened, reproducible, high-throughput IIS configuration that you can deploy to a farm and defend to an auditor. The two skills are complementary: you cannot harden what you cannot observe, and observability without a secure baseline gives you nothing clean to measure against.
