# Network Connectivity Test

A single-file PowerShell tool that can be used to test connectivity to websites and servers.

<img width="1144" height="1054" alt="image" src="https://github.com/user-attachments/assets/2673d8ce-6e25-4f4a-baf0-f8b878b511d7" />

It runs the checks **as the logged-on user or as `NT AUTHORITY\SYSTEM`**, using the same proxy, TLS and DNS settings the service itself would use.

## Why this exists

The usual way to reproduce a Publishing Service connectivity problem was:

```
psexec -s -i cmd.exe
> "C:\Program Files\Internet Explorer\iexplore.exe"
```

Because Internet Explorer used the same `IWebProxy` plumbing (WinINET) that the service uses, so whatever IE saw, the service saw.
Internet Explorer has been removed from modern Windows Server builds, and PsExec is increasingly blocked by endpoint protection.

## Requirements

| | |
|---|---|
| PowerShell | **Windows PowerShell 5.1** |
| Elevation | Only needed for the **SYSTEM** context and for editing machine-wide proxy settings |

> [!IMPORTANT]
> Save the script to a folder only administrators can change, such as `C:\Program Files\Patch My PC`. Don't run it from a shared or public folder such as `C:\Temp`.

## Quick start

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Invoke-ConnectivityTest.ps1
```

1. Pick or type a **Target**.
2. Choose **Run as**: *Logged-on user* or *SYSTEM*.
3. The checks on the left tick themselves to suit the target or can be adjusted.
4. Click **Run selected**.

## Using the tool

### What to test

**Target** accepts 4 forms:

| You type | Treated as |
|---|---|
| `https://patchmypc.com/...` | Web address |
| `\\server\share` | File share (UNC) |
| `server\share` | File share — the leading `\\` is optional |
| `server` | Server name or IP |

The dropdown is pre-populated with the endpoints the Publishing Service uses. If the Publisher is installed, a second group of endpoints is **scraped from the PatchMyPC.log**, newest first, so you can test the URL that  failed easily.

<img width="1144" height="1054" alt="image" src="https://github.com/user-attachments/assets/1fb6bb96-41c7-4845-824b-925d8be8cb7d" />

### TESTS tab

| Group | Check | What it does |
|---|---|---|
| Connectivity | **HTTP(S) GET** | Status, redirects, served host, proxy used, block-page detection |
| | **File download** | Pulls real bytes through the proxy, identifies what actually arrived, hashes it |
| | **Ports 80/443** | TCP reachability, direct and through the proxy |
| | **Ping** | ICMP round-trip |
| | **Tracert** | Hop-by-hop path *(slow)* |
| | **Nslookup** | Name resolution and which resolver answered |
| Windows server | **SMB / file share** | 445 and 139, then a real session — auth, share ACLs, dialect |
| | **RPC / WMI** | 135, the dynamic port range, a real DCOM connect, and `root\sms` |
| Security | **Handshake** | Negotiated protocol and cipher, certificate chain validation |
| | **TLS config** | What SCHANNEL has enabled on this box |
| | **Cipher suites** | What the server accepts vs what this box offers, side by side *(slow)* |
| | **Cert trust** | Builds the TLS certificate chain — and for `.cab`/`.msi`/`.exe`/`.msu`/`.msp`/`.dll` URLs the file's Authenticode signing and timestamp chains — with online revocation. Reports where each root is trusted, probes every CRL/OCSP/AIA endpoint through the account's WinINet proxy (as Windows does, whatever proxy is selected in the tool or in Publisher), checks for DigiCert Trusted Root G4 and the *Turn off Automatic Root Certificates Update* policy. When a chain is untrusted, the missing root or intermediate is saved and can be opened from the result card; for `https://*.patchmypc.com` addresses reached over an already-trusted TLS chain it can also be installed (elevated) into Trusted Root or Intermediate Certification Authorities. Maps to [Troubleshoot Certificate Trust and Revocation Checks](https://docs.patchmypc.com/patch-my-pc-publisher/troubleshoot/certificate-trust-revocation-checks) *(slow)* |
| Configuration | **DNS config** | Resolvers, suffixes, and the HOSTS entries relevant to the target |

### Automatic Test Selection

The selection follows what the target *is*:

| Target starts with / contains | Checks selected |
|---|---|
| `http://` or `https://` | HTTP(S) GET, Ports 80/443, TLS Handshake |
| a backslash (`\`) | Ping, SMB / file share |
| anything else | Ping, RPC / WMI |

This re-applies only when the *kind* of target changes.

### Run as

| Option | What it proves |
|---|---|
| **Logged-on user** | What *you* can reach. Your account holds a Kerberos ticket, so an authenticating proxy usually lets you straight through. |
| **SYSTEM** | What the **service** can reach. SYSTEM presents the machine account `DOMAIN\HOSTNAME$` — which is very often the account a proxy refuses. *Requires an elevated session.* |

### Request headers

Some vendors only serve a download when the request carries specific headers, typically a browser `User-Agent`. Publisher sends these per product, from `AdditionalDownloadHeaders` in `supportedproducts.xml`.

The section starts collapsed to one row under **Proxy** that shows what will be sent: `none`, the header count and where they came from, or the number of invalid lines. Click **Show** at the end of that row to open the product picker and, below it, the header box. Click **Hide** to fold them away again. Collapsing only hides the box; its headers are still sent.

<img width="1076" height="1077" alt="image" src="https://github.com/user-attachments/assets/ddbd4b6c-18ad-4629-b282-c3edcaffc5d7" />

Type one `Name: Value` per line. Blank lines and lines starting with `#` are skipped. Only **HTTP(S) GET**, **File download** and the **BROWSER** tab's fetch send them; every other check ignores them, and the box is greyed out when the target is not a web address. Invalid lines are listed before the run starts, not silently dropped.

**Load from product** fills the box with one product's headers, which you can then edit. It reads `supportedproducts.xml` from disk and never downloads it. It finds the install folder from the `Path` value under `HKLM\SOFTWARE\Patch My PC Publishing Service` (or its `WOW6432Node` copy), then the default Program Files folder. The `Supported Products` sub-folder copy is the fallback. Hover the list to see which file it read. When Publisher is not installed, or the file is missing or cannot be read, the list says so and is greyed out; the tooltip gives the reason. You can still type headers by hand. The file holds no download URLs, so pick the product that matches the URL yourself.

The headers behave as they do in Publisher:

- Each one **replaces** the tool's own header of the same name, so a custom `User-Agent` is the only one sent.
- They are sent exactly as written, including non-standard names such as `Method` or `Authority`.
- Compressed responses are **not** decoded. When `Accept-Encoding` gets a compressed reply, File download shows the `Content-Encoding` and notes that its size, hash and file type describe the compressed bytes. Publisher does not decompress either, so that may be what it saves to disk.

The results list every custom header that was sent, and where it came from.

When a 403, 406 or 429 comes from a vendor CDN (Akamai, Cloudflare or Amazon CloudFront, read from the response headers), **HTTP(S) GET** and **File download** say so and point here: that is usually bot protection judging the request headers, not a block on the network. A generic "Access Denied" page alone no longer counts as proof of a web filter; File download only blames a filtering product when the page names one or uses filter-specific wording.

## Results

Every check produces a card. Click a card to open its full output.
The banner at the top summarizes the run and doubles as a live progress indicator.

### LOG tab

The complete transcript. **Save log…** writes it to a text file that can be shared with support.


### BROWSER tab

Fetches a http target using the selected account and proxy.

It is a **viewer, not a browser**: page scripts are stripped before rendering, frames and plugin objects are removed, and every outbound navigation is cancelled and counted. Switch to **HTML source** to see the raw bytes exactly as received. Binary files such as installers are not read or rendered; run **File download** on them instead.

This is how you catch a captive portal or a proxy block page that returns a perfectly healthy `200 OK`.

<img width="1080" height="832" alt="image" src="https://github.com/user-attachments/assets/60bfd6ad-c7ef-4aef-812b-51b482d172fd" />

## Testing internal servers and file shares

- **SMB** checks 445 (and legacy 139), then performs a **real session setup**, so you find out about authentication, share ACLs and missing shares, not just whether a socket opens.
- **RPC / WMI** checks 135, reads the dynamic port range, then completes a **real DCOM connect** and probes `root\sms`. A firewall that opens 135 alone is the single most common reason a remote WMI or SMS Provider connection hangs, and a port scan cannot tell you that.

## Proxy

The panel is a read-out of the configured proxy:

| Row | What it is |
|---|---|
| **Windows (WinINET)** | The proxy for the account named under *Run as*. This is the one that affects the Publishing Service. |
| **Machine (WinHTTP)** | The machine-wide setting Windows services read. A separate, parallel stack — neither overrides the other. |

**Refresh** re-reads both and **Edit proxy** drops a menu with 2 entries the WinINET proxy for the account under *Run as*, and the machine-wide WinHTTP proxy

> [!IMPORTANT]
> **The Publishing Service uses its own proxy setting**
>
> The Publishing service reads the proxy configured on its **own Advanced tab**, stored in `Settings.xml`, *not* the Windows proxy. It will fall back to the **SYSTEM** WinINET proxy when no explicit proxy is set in the Publisher and one is set for SYSTEM.

Every check resolves the proxy from the registry **at the moment it runs**

## How the SYSTEM context works

No PsExec. The tool registers a **one-shot Scheduled Task** in the root of the Task Scheduler Library, runs it as `NT AUTHORITY\SYSTEM`, streams the results back live, then deletes the task **and its registry entries**.

- Run parameters are written to a file only SYSTEM and Administrators can read, DPAPI-encrypted at machine scope, and securely overwritten afterwards.
- Custom request headers travel inside that same encrypted file as plain data. They are only parsed as `Name: Value` and never run as code.
- The task never runs the script from where you saved it. Each run copies it into a new `%SystemRoot%\Temp\PMPC-ConnTest-<guid>` folder that only SYSTEM and Administrators can change, checks the copy's SHA-256 against the file as it was when the tool started, and deletes the copy when the run ends. If the original has changed since launch, the SYSTEM run is refused.
- The task is registered disabled, with an expiring trigger and `DeleteExpiredTaskAfter`, so nothing survives a crash.
- The tool only ever touches a task carrying its own marker in the description.
- **Important:** save the script to a folder only administrators can change, such as `C:\Program Files`.

> [!IMPORTANT]
> **Check the signature before you run it elevated**
>
> Neither the tool nor the SYSTEM task checks the script's signature. Both run with `-ExecutionPolicy Bypass`. A self-check would prove nothing, because a tampered script could simply remove it. Check it yourself:
>
> ```powershell
> Get-AuthenticodeSignature .\Invoke-ConnectivityTest.ps1 | Format-List Status, SignerCertificate
> ```
>
> `Status` must be `Valid` and the signer subject must start with `CN="Patch My PC, LLC"`. If the status is anything else, for example `HashMismatch` or `NotSigned`, do not run it elevated. Get a fresh copy from Patch My PC.
