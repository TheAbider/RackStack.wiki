# SIEM Forwarder

The SIEM Forwarder module ships Windows logs to a SIEM. It completes the security-operations arc — **[NPS](NPS-RADIUS) (auth) → [Always-On VPN](Always-On-VPN) (gateway) → [CIS Compliance](CIS-Compliance) (posture) → SIEM Forwarder (log shipping)** — while keeping RackStack's no-untrusted-binary discipline: it **installs no third-party agents**.

> **New in v1.107.0:** SIEM log forwarder module.

---

## Table of Contents

- [Accessing the Module](#accessing-the-module)
- [Menu Options](#menu-options)
- [Targets](#targets)
- [Supply Chain](#supply-chain)
- [CLI / Headless Mode](#cli--headless-mode)
- [Security](#security)
- [Related](#related)

---

## Accessing the Module

**Menu path:** Configure Server > Roles & Features > `[12]` SIEM Log Forwarder

The submenu shows whether WEF is configured and whether WinRM is running.

---

## Menu Options

| Option | Description |
|--------|-------------|
| **[1] Enable WinRM for WEF** | Source-side readiness (sets WinRM Automatic + Started; reversible). |
| **[2] Set WEF Collector** | Point this server at a WEC collector (no token; machine/Kerberos auth). |
| **[3] Remove WEF Collector** | Reversible teardown. |
| **[4] Configure Splunk Forwarder** | Write `outputs.conf` / `inputs.conf` for an already-installed Universal Forwarder. |
| **[5] Configure Winlogbeat** | Write `winlogbeat.yml` for an already-installed Winlogbeat. |
| **[6] Sentinel (AMA) Readiness** | Azure Arc readiness check + the exact `az` deploy commands. |
| **[7] Show Forwarder Status** | Current readiness across WEF / WinRM / agents / Arc. |

---

## Targets

| Target | What RackStack does |
|--------|---------------------|
| **Windows Event Forwarding (WEF)** | Built-in, vendor-neutral, no agent and no token. Enables WinRM and writes the `SubscriptionManager` Group Policy registry value pointing at your WEC collector. |
| **Splunk Universal Forwarder** | Config-file only — writes `outputs.conf` (HTTP Event Collector) + `inputs.conf` (Windows event log inputs) for a forwarder you already installed. HEC token handled as a SecureString. |
| **Elastic Winlogbeat** | Config-file only — writes `winlogbeat.yml` (event logs + Elasticsearch output) for an already-installed beat. API key handled as a SecureString. |
| **Microsoft Sentinel** | Read-only readiness pointer — checks Azure Arc connectivity and prints the `az` commands to deploy the Azure Monitor Agent + associate a Data Collection Rule. RackStack makes no Azure calls. |

WEF is the recommended starting point: it's the native, no-binary, no-token path for a Windows estate with a collector.

---

## Supply Chain

RackStack does **not** download or install Splunk/Winlogbeat binaries — for those targets it only writes configuration for an agent the operator has already installed. WEF installs nothing (it is built into Windows). Sentinel/AMA deployment is left to the operator's `az` / Az tooling. Net new supply-chain surface: none beyond config-file writes.

---

## CLI / Headless Mode

```powershell
# Read-only readiness (JSON-aware)
RackStack.exe -Action SIEMStatus -OutputFormat JSON

# Configure forwarding (interactive on console; reports readiness in JSON mode)
RackStack.exe -Action SIEMSetup
```

`SIEMStatus` reports `WEFConfigured`, `WinRMReady`, `SplunkInstalled`, `WinlogbeatInstalled`, and `ArcConnected`.

---

## Security

- The Splunk HEC token and Winlogbeat API key are `SecureString`, materialized only at the instant the config file is written, then zeroed — never in the Dry-Run queue, its JSON export, or any log.
- Token-bearing config is staged under the Administrators + SYSTEM-only hardened directory; the on-disk config that embeds a token (the agent requires it) is flagged sensitive.
- All state changes are Dry-Run-aware and reversible — config writes back up the prior file and the **undo restores it** (not just deletes the new one).
- Operator-supplied agent paths are validated (rooted, no traversal, no symlink/junction reparse points). WinRM is enabled via the service only — no broad `winrm quickconfig`.

---

## Related

- [Monitoring Integration](Monitoring-Integration)
- [NPS & RADIUS](NPS-RADIUS) · [Always-On VPN](Always-On-VPN) · [CIS Compliance](CIS-Compliance)
- [CLI & Automation](CLI-Automation)
