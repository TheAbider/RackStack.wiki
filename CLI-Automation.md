# CLI Automation & Headless Mode

RackStack can run without interactive menus, executing a single action and exiting with a proper exit code. This makes it suitable for automation via Ansible, RMM tools, PDQ, CI/CD pipelines, scheduled tasks, or any tool that can execute PowerShell.

Added in v1.22.0. The `-Action` parameter triggers headless mode -- no menus, no user interaction required.

---

## Quick Start

```powershell
RackStack.exe -Action <Action> [-Tier <Tier>] [-Config <path>] [-OutputFormat <Format>] [-Silent]
```

Run as Administrator. When `-Action` is specified, RackStack runs the action and exits with code `0` (success) or `1` (error).

**Minimal example** -- run a health check:

```powershell
.\RackStack.exe -Action HealthCheck
```

**Full example** -- aggressive cleanup, no prompts:

```powershell
.\RackStack.exe -Action Cleanup -Tier Aggressive -Silent
```

---

## Actions

### Cleanup

Runs disk cleanup. The `-Tier` parameter controls how aggressive the cleanup is.

| Tier | Behavior |
|------|----------|
| `Light` | Quick clean -- temp files, recycle bin |
| `Standard` | Standard clean -- adds Windows Update cleanup, log files (default) |
| `Aggressive` | Deep clean -- adds component store, font cache, additional system caches |

```powershell
.\RackStack.exe -Action Cleanup -Tier Standard
```

### Debloat

Removes bloatware and disables telemetry. Auto-detects whether the OS is Windows Server or Workstation and runs the appropriate debloat profile.

| Tier | Behavior |
|------|----------|
| `Light` | Conservative -- removes only the most common bloatware |
| `Standard` | Balanced -- broader app removal, telemetry reduction (default) |
| `Aggressive` | Maximum -- removes all identified bloatware, disables all non-essential services |

```powershell
# Server auto-detection
.\RackStack.exe -Action Debloat -Tier Standard

# Aggressive debloat, auto-confirm everything
.\RackStack.exe -Action Debloat -Tier Aggressive -Silent
```

### HealthCheck

Runs a system health report covering CPU, memory, disk, network, services, and event log warnings.

```powershell
.\RackStack.exe -Action HealthCheck
```

### QuickScan

Combines three reports into one pass -- system health, disk space analysis, and debloat recommendations. Best for first-time assessment of a server.

```powershell
.\RackStack.exe -Action QuickScan
```

### Inventory

Gathers a complete server inventory and outputs it as structured data. Designed for CMDB integration, asset management, and fleet documentation.

```powershell
.\RackStack.exe -Action Inventory -OutputFormat JSON -Silent
```

The inventory includes: hostname, domain membership, OS details, CPU, RAM, serial number, BIOS version, motherboard, physical disks, volumes, network adapters (with IPs, MACs, VLANs, DNS), installed roles/features, licensing status, firewall state, RDP/WinRM status, power plan, timezone, and uptime.

**Fleet inventory example:**

```powershell
$servers = @("SERVER01", "SERVER02", "SERVER03")
$fleet = Invoke-Command -ComputerName $servers -ScriptBlock {
    C:\Temp\RackStack\RackStack.exe -Action Inventory -OutputFormat JSON -Silent | ConvertFrom-Json
}
$fleet | Select-Object @{N='Host';E={$_.Inventory.Hostname}},
    @{N='OS';E={$_.Inventory.OS.Caption}},
    @{N='CPU';E={$_.Inventory.CPU.Name}},
    @{N='RAM';E={"$($_.Inventory.MemoryGB) GB"}},
    @{N='Uptime';E={"$($_.Inventory.UptimeDays) days"}} | Format-Table
```

### DriftCheck

Detects configuration drift by comparing the current server state against a saved baseline. Has two modes depending on whether `-Config` is provided.

**Capture mode** -- save the current server state as a baseline (no `-Config`):

```powershell
.\RackStack.exe -Action DriftCheck -Silent
```

This captures the current state (hostname, domain, timezone, power plan, network config, roles, licensing, firewall, remote access, etc.) and saves it as a timestamped JSON file in the config directory (`%USERPROFILE%\.rackstackconfig\baselines\`).

**Compare mode** -- check current state against a saved baseline:

```powershell
.\RackStack.exe -Action DriftCheck -Config "C:\baselines\server01-baseline.json" -Silent
```

Compares every setting in the baseline against the live server state and reports matches/drifts. Exit code `0` means no drift detected.

**Fleet drift monitoring example:**

```powershell
$servers = @("SERVER01", "SERVER02", "SERVER03")
$drifted = Invoke-Command -ComputerName $servers -ScriptBlock {
    $result = C:\Temp\RackStack\RackStack.exe -Action DriftCheck `
        -Config "C:\baselines\$env:COMPUTERNAME.json" `
        -OutputFormat JSON -Silent | ConvertFrom-Json
    if ($result.Status -eq 'Drifted') { $result }
}
$drifted | Select-Object Hostname, DriftCount, @{N='Drifts';E={
    ($_.Checks | Where-Object { -not $_.Match } | ForEach-Object { $_.Setting }) -join ', '
}} | Format-Table
```

### Snapshot

Captures a point-in-time performance snapshot (CPU load, memory usage, disk space per volume, network adapter statistics) and saves it to the metrics directory. Designed for scheduled collection to build trend data over time.

```powershell
.\RackStack.exe -Action Snapshot -Silent
```

Snapshots are saved as JSON files in `%USERPROFILE%\.rackstackconfig\metrics\` and feed into the HTML Trend Report (Operations menu), which generates visual CPU/memory/disk charts with "days until full" estimates.

**Scheduled collection** -- set up a Windows Scheduled Task to collect snapshots every 4 hours:

```powershell
$action = New-ScheduledTaskAction -Execute "C:\Temp\RackStack\RackStack.exe" -Argument "-Action Snapshot -Silent"
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Hours 4)
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest
Register-ScheduledTask -TaskName "RackStack Metrics" -Action $action -Trigger $trigger -Principal $principal -Description "Collect performance snapshots for trend analysis"
```

### Compliance

Runs a unified compliance report combining system health, deployment readiness checks, and optional drift detection into a single output.

**Basic compliance check:**

```powershell
.\RackStack.exe -Action Compliance -OutputFormat JSON -Silent
```

**With drift comparison against a saved baseline:**

```powershell
.\RackStack.exe -Action Compliance -Config "C:\baselines\server01.json" -OutputFormat JSON -Silent
```

The readiness assessment checks 15+ items across identity (hostname, domain), remote access (RDP, WinRM), roles (Hyper-V, MPIO, Failover Clustering), network (firewall, adapters, DNS), system (power plan, reboot pending, licensing, time sync), storage (C: drive space), and security (Defender). Each check returns OK, Warn, or Fail.

**Fleet compliance monitoring:**

```powershell
$servers = @("SERVER01", "SERVER02", "SERVER03")
$reports = Invoke-Command -ComputerName $servers -ScriptBlock {
    C:\Temp\RackStack\RackStack.exe -Action Compliance -OutputFormat JSON -Silent | ConvertFrom-Json
}
$reports | Select-Object @{N='Host';E={$_.Hostname}},
    @{N='Health';E={$_.Health.Health}},
    @{N='Readiness';E={"$($_.Readiness.Score)%"}},
    @{N='Issues';E={$_.Health.Issues}} | Format-Table
```

### Harden

Runs a CIS-lite security hardening audit, checking protocol security, account security, network configuration, remote access, system security, audit/logging settings, endpoint protection, and unnecessary services. Returns a pass/fail/warn score for each check and an overall hardening percentage.

**Basic security audit:**

```powershell
.\RackStack.exe -Action Harden -OutputFormat JSON -Silent
```

Checks include:
- **Protocol**: SMBv1 disabled, NTLMv1 disabled, TLS 1.0/1.1 disabled
- **Account**: Guest account disabled, built-in Administrator status
- **Network**: Windows Firewall (all profiles), admin shares, WinRM encryption
- **Remote Access**: RDP Network Level Authentication (NLA)
- **System**: UAC enabled, screen lock timeout configured
- **Audit**: PowerShell script block logging, command line process auditing
- **Endpoint**: Defender real-time protection, BitLocker (C:), Windows Update service
- **Services**: Remote Registry, Fax, Telephony (flagged if running)

**Fleet security posture monitoring:**

```powershell
$servers = @("SERVER01", "SERVER02", "SERVER03")
$audits = Invoke-Command -ComputerName $servers -ScriptBlock {
    C:\Temp\RackStack\RackStack.exe -Action Harden -OutputFormat JSON -Silent | ConvertFrom-Json
}
$audits | Select-Object @{N='Host';E={$_.Hostname}},
    @{N='Score';E={"$($_.Score)%"}},
    @{N='Passed';E={$_.Summary.Passed}},
    @{N='Failed';E={$_.Summary.Failed}} | Format-Table
```

**Note:** `-Tier` is ignored for this action. The audit always runs all checks.

### Remediate

Automatically fixes drifted settings by comparing current state to a saved baseline and applying corrections. Requires `-Config <baseline.json>`.

**Basic remediation:**

```powershell
.\RackStack.exe -Action Remediate -Config "C:\baselines\server01.json" -OutputFormat JSON -Silent
```

Supported remediations: Timezone, Power Plan, RDP, WinRM, DNS, IP Address/Gateway, Windows Features (Hyper-V, MPIO, Failover Clustering), Hostname. Domain join is flagged as Manual (requires credentials). Feature uninstall is skipped (destructive). Hostname is applied last (triggers reboot).

**Fleet remediation pipeline:**

```powershell
# 1. Capture baseline from golden image
.\RackStack.exe -Action DriftCheck -OutputFormat JSON -Silent > golden-baseline.json

# 2. Remediate drifted servers
$servers = @("SERVER01", "SERVER02")
Invoke-Command -ComputerName $servers -ScriptBlock {
    C:\Temp\RackStack\RackStack.exe -Action Remediate -Config "\\share\golden-baseline.json" -OutputFormat JSON -Silent | ConvertFrom-Json
} | Select-Object @{N='Host';E={$_.Hostname}},
    @{N='Fixed';E={$_.Summary.Fixed}},
    @{N='Failed';E={$_.Summary.Failed}},
    @{N='Reboot';E={$_.RebootRequired}} | Format-Table
```

**Note:** `-Tier` is ignored for this action.

### Aggregate

Added in v1.32.0. Reads a directory of JSON output files from previous CLI runs and produces a fleet-wide summary report. Auto-detects the action type from each file and aggregates per type.

```powershell
# Aggregate all JSON reports in a directory
.\RackStack.exe -Action Aggregate -Config "C:\Reports\fleet" -OutputFormat JSON

# Also accepts a single JSON array file
.\RackStack.exe -Action Aggregate -Config "C:\Reports\all-reports.json" -OutputFormat JSON
```

**Supported aggregations by action type:**

| Action | Aggregated Metrics |
|--------|-------------------|
| HealthCheck | Health status distribution (OK/Warning/Critical) |
| Harden | Score avg/min/max, top 10 common failures across fleet |
| Compliance | Readiness score stats, total drift items, hosts with drift |
| Inventory | OS distribution, domain distribution, top roles |
| Snapshot | CPU/memory/disk avg/min/max across hosts |
| Remediate | Total fixed/skipped/failed/manual, hosts needing reboot |

**Fleet monitoring pipeline example:**

```powershell
# Collect reports from fleet, then aggregate
$servers = Get-Content "C:\servers.txt"
foreach ($s in $servers) {
    Invoke-Command -Computer $s { C:\Tools\RackStack.exe -Action Harden -OutputFormat JSON -Silent } |
        Set-Content "C:\Reports\fleet\$s-harden.json"
}
.\RackStack.exe -Action Aggregate -Config "C:\Reports\fleet" -OutputFormat JSON | ConvertFrom-Json
```

**Note:** `-Tier` is ignored for this action.

### Compare

Added in v1.32.0. Performs side-by-side comparison of two JSON outputs from previous CLI runs. Takes two comma-separated file paths via `-Config`.

```powershell
# Compare inventory of two servers
.\RackStack.exe -Action Compare -Config "server01-inventory.json,server02-inventory.json" -OutputFormat JSON

# Compare security posture between hosts
.\RackStack.exe -Action Compare -Config "C:\Reports\host-a-harden.json,C:\Reports\host-b-harden.json"
```

**Action-specific comparison features:**

| Action | Compared Properties |
|--------|-------------------|
| Inventory | OS, version, domain, manufacturer, model, CPU, cores, memory, roles, volume count |
| Snapshot | CPU%, memory%, per-disk used% with delta calculations |
| Harden | Overall score, passed/failed counts, per-check status diff |
| Compliance | Readiness score, passed checks, drift count |
| HealthCheck | Health status, issue count |
| *(any other)* | Generic property-level JSON comparison |

Console output shows a color-coded table with OK/DIFF indicators. JSON output includes a `Differences` array with `{Property, HostA, HostB, Match}` per item.

**Note:** `-Tier` is ignored for this action.

### Export

Added in v1.33.0, expanded to 11 sections in v1.38.0. Captures a comprehensive server profile in a single pass.

```powershell
# Full 11-section server profile
.\RackStack.exe -Action Export -OutputFormat JSON -Silent > server01-export.json

# Partial export — only specific sections
.\RackStack.exe -Action Export -Config "Health,Hardening,Network" -OutputFormat JSON -Silent
```

**All 11 sections:**

| Section | Data |
|---------|------|
| `Health` | System health check (same as `-Action HealthCheck`) |
| `Inventory` | Hardware, OS, roles, volumes (same as `-Action Inventory`) |
| `Hardening` | CIS-lite security posture score + per-check details (same as `-Action Harden`) |
| `Snapshot` | Real-time CPU, memory, disk performance counters (same as `-Action Snapshot`) |
| `Certificates` | Expiry audit across 5 stores: Personal, Root CA, Intermediate CA, Web Hosting, Remote Desktop |
| `ListeningPorts` | TCP listeners with process names and well-known service labels |
| `Software` | Installed software from 64-bit and 32-bit registry hives, deduplicated |
| `Uptime` | CIM uptime with status (OK/Warning/Critical) + reboot history |
| `Services` | Key service status audit from configurable monitored service list |
| `Events` | Critical/Error event log summary from System + Application (last 24 hours) |
| `Network` | Adapter configuration: IPv4, gateway, DNS, VLAN, NIC error counters |

**Section filtering:** Use `-Config` with a comma-separated list of section names to run only the sections you need. The JSON output includes a `Sections` array showing which sections were included, and only contains keys for sections that were run.

```powershell
# Quick security audit
.\RackStack.exe -Action Export -Config "Hardening,Certificates,ListeningPorts,Services" -OutputFormat JSON

# Network and services only
.\RackStack.exe -Action Export -Config "Network,Services" -OutputFormat JSON
```

Invalid section names produce an error with the list of valid names.

**Fleet export pipeline:**

```powershell
$servers = Get-Content "C:\servers.txt"
foreach ($s in $servers) {
    Invoke-Command -Computer $s {
        C:\Tools\RackStack.exe -Action Export -OutputFormat JSON -Silent
    } | Set-Content "C:\Reports\$s-export.json"
}
# Then aggregate all exports
.\RackStack.exe -Action Aggregate -Config "C:\Reports" -OutputFormat JSON
```

**Note:** `-Tier` is ignored. `-Config` is used for section filtering (default: all 11 sections).

### Trend

Added in v1.33.0. Analyzes performance snapshots from a single host over time. Reads a directory of snapshot JSON files, sorts by timestamp, and calculates resource usage trends.

```powershell
# Analyze snapshots collected over time
.\RackStack.exe -Action Trend -Config "C:\metrics\SERVER01" -OutputFormat JSON
```

**Metrics analyzed:**

| Metric | Values | Direction |
|--------|--------|-----------|
| CPU % | Avg, Min, Max, First, Last | Rising / Falling / Stable |
| Memory % | Avg, Min, Max, First, Last | Rising / Falling / Stable |
| Disk % (per drive) | Avg, Min, Max, First, Last | Rising / Falling / Stable |

Direction is determined by comparing first and last values: change > 5% = Rising, < -5% = Falling, otherwise Stable. Console output color-codes rising metrics as warnings.

Requires at least 2 snapshot files. Pair with `-Action Snapshot` scheduled via Windows Task Scheduler to build up trend data automatically.

**Note:** `-Tier` is ignored for this action.

### CertCheck

Audits certificate expiry across five local machine certificate stores: Personal (My), Trusted Root CA, Intermediate CA, Web Hosting, and Remote Desktop. Categorizes each certificate as Expired, Critical (≤7 days), Warning (≤30 days), Expiring (≤90 days), or Valid.

```powershell
.\RackStack.exe -Action CertCheck -OutputFormat JSON -Silent
```

**Note:** `-Tier` and `-Config` are ignored for this action.

### ReportHTML

Generates HTML reports from the command line. Requires `-Config` to specify the report type: `Health`, `Readiness`, or `Trend`. Reports are saved to the Desktop with a timestamped filename.

```powershell
# Generate a health report
.\RackStack.exe -Action ReportHTML -Config Health -Silent

# Generate a readiness report
.\RackStack.exe -Action ReportHTML -Config Readiness -Silent

# Generate a trend report (requires saved performance snapshots)
.\RackStack.exe -Action ReportHTML -Config Trend -Silent
```

| Report Type | Content |
|-------------|---------|
| `Health` | System performance, storage health, network status, security posture |
| `Readiness` | Deployment readiness assessment |
| `Trend` | Performance trend visualization over time |

**Note:** `-Tier` is ignored for this action.

### ListeningPorts

Scans all TCP listening endpoints on the local machine. Returns port numbers, bind addresses, owning process names and PIDs, and well-known service labels.

```powershell
.\RackStack.exe -Action ListeningPorts -OutputFormat JSON -Silent
```

**Note:** `-Tier` and `-Config` are ignored for this action.

### SoftwareList

Inventories installed software from both 64-bit and 32-bit registry hives. Deduplicates entries and includes name, version, publisher, install date, and estimated size.

```powershell
.\RackStack.exe -Action SoftwareList -OutputFormat JSON -Silent
```

**Note:** `-Tier` and `-Config` are ignored for this action.

### Uptime

Reports current uptime with status classification (OK, Warning at 30+ days, Critical at 60+ days) and recent reboot history from the Windows event log. Detects both planned restarts (Event ID 1074) and unexpected shutdowns (Event ID 6008).

```powershell
.\RackStack.exe -Action Uptime -OutputFormat JSON -Silent
```

**Note:** `-Tier` and `-Config` are ignored for this action.

### ServiceAudit

Added in v1.37.0. Audits key Windows services against a configurable monitored service list. The service list comes from `rackstack.config.json` `MonitoredServices` array, or uses a built-in fallback (Hyper-V, Cluster, iSCSI, WinRM, DNS, Windows Update, SMB, Event Log, Netlogon, AD DS, etc.).

```powershell
.\RackStack.exe -Action ServiceAudit -OutputFormat JSON -Silent
```

Reports each service's status (Running/Stopped), startup type (Auto/Manual/Disabled), and a health classification. Services that are set to **Automatic but not Running** are flagged as misconfigured.

**Exit code behavior:** Returns exit code **1** if any automatic service is stopped. This makes `ServiceAudit` suitable for monitoring pipelines and alerting — a non-zero exit code signals an actionable issue.

**Note:** `-Tier` is ignored. `-Config` is ignored (service list comes from rackstack.config.json).

### EventAudit

Added in v1.37.0. Scans System and Application event logs for Critical (Level 1) and Error (Level 2) events within a configurable time window.

```powershell
# Default: last 24 hours
.\RackStack.exe -Action EventAudit -OutputFormat JSON -Silent

# Custom: last 48 hours
.\RackStack.exe -Action EventAudit -Config 48 -OutputFormat JSON -Silent
```

Groups errors by source (ProviderName) for quick triage. The `-Config` parameter accepts a number of hours to look back (default: 24). Console output shows a summary with top error sources. JSON output includes full event details (time, log, level, event ID, source, message).

**Note:** `-Tier` is ignored.

### NetInfo

Added in v1.37.0. Captures network adapter configuration in a single pass — much faster than a full Inventory scan when you only need network data.

```powershell
.\RackStack.exe -Action NetInfo -OutputFormat JSON -Silent
```

**Data collected per adapter:**

| Field | Description |
|-------|-------------|
| Name | Adapter name (e.g., "Ethernet", "Management") |
| Description | Interface description (e.g., "Intel X710") |
| Status | Up / Down / Disconnected / Disabled |
| MacAddress | Hardware address |
| Speed | Link speed (e.g., "10 Gbps") |
| IPv4 | Array of IPv4 addresses with prefix length |
| Gateway | Default gateway |
| DNS | DNS server addresses |
| VlanID | VLAN tag (if configured) |
| InErrors / OutErrors | NIC error counters |

Summary includes total adapter count, up/down counts, and NIC error flag.

**Note:** `-Tier` and `-Config` are ignored for this action.

### ScheduledExport

Creates, removes, or checks the status of a Windows Scheduled Task that runs the Export action on a recurring schedule. Uses `-Tier` for sub-commands: `Register`, `Unregister`, `Status` (default).

```powershell
# Register a daily export
.\RackStack.exe -Action ScheduledExport -Tier Register -Config "C:\Exports,Daily"

# Register with specific sections only
.\RackStack.exe -Action ScheduledExport -Tier Register -Config "C:\Exports,Hourly,Health,Network,Services"

# Check status
.\RackStack.exe -Action ScheduledExport -OutputFormat JSON

# Unregister
.\RackStack.exe -Action ScheduledExport -Tier Unregister
```

**Config format for Register:** `<OutputDir>,<Frequency>[,Section1,Section2,...]`

| Parameter | Description |
|-----------|-------------|
| OutputDir | Directory for export JSON files (created if missing) |
| Frequency | `Hourly`, `Daily` (2:00 AM), or `Weekly` (Monday 2:00 AM) |
| Sections | Optional comma-separated section names (same as Export `-Config`) |

The task runs as SYSTEM with highest privileges. Daily and Weekly default to 2:00 AM. Hourly repeats every 60 minutes. Export files are rotated (last 30 kept).

### ValidateConfig

Pre-flight validation of a batch configuration JSON file without executing it. Parses the file, checks all field types and values, counts active steps, and reports errors and warnings.

```powershell
# Validate a batch config
.\RackStack.exe -Action ValidateConfig -Config "C:\Configs\server01.json"

# Validate with JSON output for automation
.\RackStack.exe -Action ValidateConfig -Config "batch_config.json" -OutputFormat JSON
```

Validates: ConfigType, Hostname (RFC), IP addresses (IPv4), SubnetCIDR (1-32), boolean fields, power plan names, storage backend types, VirtualSwitchType, CustomVNICs array, DC promotion settings, iSCSIHostNumber range, UNC paths, and logical consistency (e.g., IP requires Gateway).

Exit code `0` = valid (may have warnings), `1` = invalid (has errors) or bad JSON.

### Watch

Threshold-based monitoring health gate. Runs configurable checks and exits with code 0 (all clear) or code 1 (any threshold breached). Designed for scheduled tasks, CI pipelines, and monitoring integrations.

```powershell
# Run with sensible defaults (CPU 90%, memory 90%, disk 95%, uptime 60 days, certs 7 days)
.\RackStack.exe -Action Watch -OutputFormat JSON -Silent

# Run with custom thresholds
.\RackStack.exe -Action Watch -Config "C:\thresholds.json" -OutputFormat JSON
```

**Threshold config (thresholds.json):**
```json
{
    "CPU": { "MaxPercent": 85 },
    "Memory": { "MaxPercent": 80 },
    "Disk": { "MaxUsedPercent": 90 },
    "Uptime": { "MaxDays": 30 },
    "Certificates": { "MinDaysToExpiry": 14 },
    "Services": { "RequireRunning": ["WinRM", "vmms", "ClusSvc"] },
    "Events": { "MaxCriticalCount": 0, "HoursBack": 12 }
}
```

All sections are optional — omitted sections use defaults. Only include what you want to customize.

| Check | Default Threshold | Description |
|-------|-------------------|-------------|
| CPU | 90% | Average CPU load across all processors |
| Memory | 90% | Physical memory usage |
| Disk | 95% per drive | Each fixed drive checked separately |
| Uptime | 60 days | Days since last reboot |
| Certificates | 7 days | Certs in My/WebHosting/RemoteDesktop stores |
| Services | (none) | Specific services that must be running |
| Events | 0 critical (24h) | Critical events in System + Application logs |

### Query

Search a directory of Export JSON files for hosts matching a query expression. Makes the export archive queryable without writing custom scripts.

```powershell
# Find hosts with port 3389 open
.\RackStack.exe -Action Query -Config "C:\exports,ListeningPorts.LocalPort=3389" -OutputFormat JSON

# Find hosts with SQL Server installed
.\RackStack.exe -Action Query -Config "C:\exports,Software.Name~SQL"

# Find hosts with hardening score below 60
.\RackStack.exe -Action Query -Config "C:\exports,Hardening.Score<60"

# Find hosts with expired certificates
.\RackStack.exe -Action Query -Config "C:\exports,Certificates.Status=Expired"
```

**Config format:** `<directory>,<query expression>`

**Query operators:**

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Equals | `Services.Health=FAIL` |
| `~` | Contains | `Software.Name~Chrome` |
| `>` | Greater than | `Uptime.Days>60` |
| `<` | Less than | `Hardening.Score<70` |

Works with any JSON files that have a `Hostname` field — Export, Inventory, Compliance, etc.

### Diff

Deep-diff two Export JSON profiles from the same host at different times. Detects changes across 8 sections: Software, ListeningPorts, Services, Certificates, Network, Hardening score, Health status, and Uptime (reboots). Exits code 1 when changes are detected, making it a CI/pipeline drift gate.

```powershell
# Compare two export snapshots
.\RackStack.exe -Action Diff -Config "C:\exports\SERVER01_20260301.json,C:\exports\SERVER01_20260313.json"

# JSON output for automation
.\RackStack.exe -Action Diff -Config "baseline.json,current.json" -OutputFormat JSON

# CI drift gate: exit 1 if anything changed
.\RackStack.exe -Action Diff -Config "old.json,new.json" -Silent
if ($LASTEXITCODE -ne 0) { Write-Host "Drift detected!" }
```

**Config format:** `<old_export.json>,<new_export.json>` — two comma-separated file paths.

**What gets diffed:**

| Section | Key Field | Compares |
|---------|-----------|----------|
| Software | Name | Version changes, additions, removals |
| ListeningPorts | LocalPort | New/closed ports, process/bind changes |
| Services | Name | Status, StartType, Health changes |
| Certificates | Thumbprint | Status, DaysRemaining changes |
| Network | Name | Status, IPv4, Gateway, DNS, Speed changes |
| Hardening | — | Score delta (numeric) |
| Health | — | Overall health status change |
| Uptime | — | Reboot detection (uptime decreased) |

Pairs with **Baseline** for known-good-state tracking: capture a baseline, then Diff against later exports to detect drift.

### Baseline

Capture a full Export profile as a timestamped baseline file, or check the status of existing baselines. Baselines include all 11 Export sections (Health, Inventory, Hardening, Snapshot, Certificates, ListeningPorts, Software, Uptime, Services, Events, Network) plus baseline metadata.

```powershell
# Save a baseline (default sub-command)
.\RackStack.exe -Action Baseline -Config "C:\baselines" -Silent

# Check latest baseline status
.\RackStack.exe -Action Baseline -Config "C:\baselines" -Tier Status -OutputFormat JSON

# Save + JSON output
.\RackStack.exe -Action Baseline -Config "C:\baselines" -OutputFormat JSON -Silent
```

**Sub-commands** (via `-Tier`):

| Sub-command | Description |
|-------------|-------------|
| `Save` (default) | Runs all 11 Export sections, saves as `HOSTNAME_baseline_YYYYMMDD_HHmmss.json` |
| `Status` | Shows the latest baseline file for the current host |

**Config:** optional directory path for baseline storage. Defaults to `C:\Temp\RackStack\baselines`.

**Workflow — baseline + diff drift detection:**

```powershell
# 1. Capture known-good baseline after setup
.\RackStack.exe -Action Baseline -Config "C:\baselines" -Silent

# 2. Later: take a new export
.\RackStack.exe -Action Export -Config "C:\exports\current.json" -Silent

# 3. Diff against baseline
.\RackStack.exe -Action Diff -Config "C:\baselines\SERVER01_baseline_20260313_140000.json,C:\exports\current.json" -OutputFormat JSON
```

### Alert

Detect threshold breaches or configuration drift, then dispatch notifications via webhook (Slack, Teams, generic JSON POST), email (SMTP), or Windows Event Log.

```powershell
# Watch mode (default): detect threshold breaches, then notify
.\RackStack.exe -Action Alert -Config "C:\alert-config.json" -OutputFormat JSON

# Diff mode: detect config changes, then notify
.\RackStack.exe -Action Alert -Config "C:\alert-config.json" -Tier Diff

# Test mode: send test notification to all channels
.\RackStack.exe -Action Alert -Config "C:\alert-config.json" -Tier Test
```

**Sub-commands** (via `-Tier`):

| Sub-command | Description |
|-------------|-------------|
| `Watch` (default) | Run threshold checks, alert if any breach detected |
| `Diff` | Run export diff (requires DiffPaths in config), alert on changes |
| `Test` | Send a test notification to all enabled channels |

**Alert config JSON:**

```json
{
    "Channels": {
        "Webhook": {
            "Enabled": true,
            "URL": "https://hooks.slack.com/services/...",
            "BodyTemplate": "slack"
        },
        "Email": {
            "Enabled": true,
            "SmtpServer": "smtp.example.com",
            "SmtpPort": 587,
            "UseSsl": true,
            "From": "rackstack@example.com",
            "To": ["ops@example.com"]
        },
        "EventLog": {
            "Enabled": true,
            "LogName": "Application",
            "Source": "RackStack"
        }
    },
    "Thresholds": { "CPU": { "MaxPercent": 85 } },
    "DiffPaths": { "Old": "C:\\baselines\\old.json", "New": "C:\\exports\\new.json" }
}
```

**Webhook templates:** `payload` (raw JSON), `slack` (Slack message format), `teams` (Teams MessageCard).

### FleetScan

Execute any RackStack action across multiple remote servers via WinRM. Configurable parallelism, per-host timeout, and optional result persistence. Turns any single-server CLI action into a fleet-wide operation.

```powershell
# Run Watch across fleet
.\RackStack.exe -Action FleetScan -Config "C:\fleet-config.json" -OutputFormat JSON

# Run HealthCheck across fleet with results saved
.\RackStack.exe -Action FleetScan -Config "C:\fleet-healthcheck.json" -OutputFormat JSON -Silent
```

**Fleet config JSON:**

```json
{
    "Targets": ["SERVER01", "SERVER02", "SERVER03"],
    "Action": "Watch",
    "ActionConfig": "C:\\thresholds.json",
    "Parallel": 5,
    "TimeoutSeconds": 300,
    "OutputDir": "C:\\fleet-results"
}
```

**Targets** can be:
- An inline JSON array of hostnames
- A path to a `.txt` file (one hostname per line, `#` comments allowed)
- A path to a `.json` file (JSON array of hostnames)

**Requirements:** WinRM must be enabled on target servers. RackStack must be installed on each target (use `Install-RackStack.ps1` for bootstrap deployment).

**Result persistence:** When `OutputDir` is specified, individual per-host JSON results are saved along with a fleet summary file. These files are compatible with Query, Aggregate, and Diff actions.

### PatchStatus

Reports patch currency by querying installed hotfixes and Windows Update history. Classifies patch state and detects pending reboots. Exits code 1 when patch currency is Critical (60+ days) or a reboot is pending.

```powershell
# Basic patch check
.\RackStack.exe -Action PatchStatus -OutputFormat JSON -Silent

# Show last 25 updates instead of default 15
.\RackStack.exe -Action PatchStatus -Config 25 -OutputFormat JSON

# Fleet-wide patch audit
.\RackStack.exe -Action FleetScan -Config "fleet-patchstatus.json" -OutputFormat JSON
```

**Config:** Optional integer — maximum number of recent updates to return (default: 15).

**Patch currency classification:**

| Classification | Days Since Last Patch | Exit Code |
|---------------|----------------------|-----------|
| OK | 0-30 | 0 |
| Warning | 31-60 | 0 |
| Critical | 61+ | 1 |

Also checks: pending reboot (registry keys), Windows Update service status (running/stopped/startup type).

### UserAudit

Audits all local user accounts for security hygiene. Detects stale accounts, old/expired passwords, never-logged-in users, and Administrators group membership. Exits code 1 when any issues are detected.

```powershell
# Default thresholds (365 day password age, 90 day stale login)
.\RackStack.exe -Action UserAudit -OutputFormat JSON -Silent

# Custom thresholds: 180 day password age, 60 day stale login
.\RackStack.exe -Action UserAudit -Config "180,60" -OutputFormat JSON

# Fleet-wide user audit
.\RackStack.exe -Action FleetScan -Config "fleet-useraudit.json" -OutputFormat JSON
```

**Config:** Optional `passwordAgeDays,staleLoginDays` thresholds (default: `365,90`).

**Issue flags:**

| Flag | Meaning |
|------|---------|
| `OLD PWD` | Password age exceeds threshold (default 365 days) |
| `AGING` | Password age > 90 days but under threshold |
| `EXPIRED` | Password has expired |
| `STALE` | Enabled account, no login in threshold period (default 90 days) |
| `NO LOGIN` | Enabled account that has never logged in |

### Batch

Runs JSON-driven full server configuration. Requires `-Config` pointing to a batch config file. See [Batch Mode](Batch-Mode) for the full config reference, template generation, and all 24 batch steps.

```powershell
.\RackStack.exe -Action Batch -Config "C:\Configs\server01.json" -Silent
```

---

## Tiers

The `-Tier` parameter applies to `Cleanup` and `Debloat` actions. It defaults to `Standard` when omitted.

| Tier | Description |
|------|-------------|
| `Light` | Minimal changes, safest option |
| `Standard` | Recommended balance of thoroughness and safety |
| `Aggressive` | Maximum cleanup/removal, review results afterward |

Other actions (`HealthCheck`, `QuickScan`, `Batch`, `Inventory`, `DriftCheck`, `Snapshot`, `Compliance`, `Harden`, `Remediate`, `Aggregate`, `Compare`, `Export`, `Trend`, `CertCheck`, `ReportHTML`, `ListeningPorts`, `SoftwareList`, `Uptime`, `ServiceAudit`, `EventAudit`, `NetInfo`, `ValidateConfig`, `Watch`, `Query`, `Diff`, `FleetScan`, `PatchStatus`, `UserAudit`) ignore the `-Tier` parameter. `ScheduledExport` uses `-Tier` for sub-commands (`Register`, `Unregister`, `Status`). `Baseline` uses `-Tier` for sub-commands (`Save`, `Status`). `Alert` uses `-Tier` for sub-commands (`Watch`, `Diff`, `Test`).

---

## Silent Mode

The `-Silent` switch auto-confirms all prompts and uses safe defaults. No user interaction is required.

```powershell
.\RackStack.exe -Action Cleanup -Tier Aggressive -Silent
```

This is essential for unattended automation -- without `-Silent`, some actions may pause for confirmation.

---

## JSON Output Mode

Added in v1.23.0. The `-OutputFormat` parameter controls how results are returned. The default is `Console` (human-readable table output). Set `-OutputFormat JSON` to get machine-parseable JSON on stdout, which is ideal for automation pipelines that need to process results programmatically.

```powershell
.\RackStack.exe -Action HealthCheck -OutputFormat JSON -Silent
```

When `-OutputFormat JSON` is used, RackStack writes a single JSON object to stdout and suppresses all decorative console output (banners, colors, box-drawing). Exit codes still work the same way (`0` success, `1` error).

### HealthCheck / QuickScan JSON

`HealthCheck` and `QuickScan` return the same JSON structure. QuickScan simply combines multiple checks into one pass.

```json
{
  "Tool": "RackStack",
  "Version": "1.23.0",
  "Action": "HealthCheck",
  "Hostname": "SERVER01",
  "Timestamp": "2026-03-13T14:30:00Z",
  "Health": "Warning",
  "Issues": 2,
  "Sections": {
    "System": {
      "Hostname": "SERVER01",
      "OS": "Microsoft Windows Server 2022 Datacenter",
      "Build": "20348.2340",
      "Uptime": "14.06:22:15",
      "LastBoot": "2026-02-27T08:07:45Z"
    },
    "CPU": {
      "Name": "Intel Xeon E-2388G",
      "Cores": 8,
      "LogicalProcessors": 16,
      "UsagePercent": 12.4,
      "Status": "OK"
    },
    "Memory": {
      "TotalGB": 64.0,
      "UsedGB": 38.2,
      "FreeGB": 25.8,
      "UsagePercent": 59.7,
      "Status": "OK"
    },
    "Disks": [
      {
        "Drive": "C:",
        "Label": "System",
        "SizeGB": 237.0,
        "FreeGB": 82.4,
        "FreePercent": 34.8,
        "Status": "OK"
      },
      {
        "Drive": "D:",
        "Label": "Data",
        "SizeGB": 931.5,
        "FreeGB": 45.1,
        "FreePercent": 4.8,
        "Status": "Warning"
      }
    ],
    "NetworkAdapters": [
      {
        "Name": "Ethernet 1",
        "Status": "Up",
        "Speed": "10 Gbps",
        "IPAddress": "10.0.1.50",
        "VLAN": 100
      }
    ],
    "Services": {
      "Total": 142,
      "Running": 98,
      "Stopped": 44,
      "FailedAutoStart": [
        {
          "Name": "wuauserv",
          "DisplayName": "Windows Update",
          "StartType": "Automatic",
          "Status": "Stopped"
        }
      ]
    },
    "Firewall": {
      "Domain": true,
      "Private": true,
      "Public": true
    }
  }
}
```

The `Health` field is one of `OK`, `Warning`, or `Critical`. The `Issues` field is a count of items flagged as `Warning` or `Critical` across all sections (e.g., low disk space, failed auto-start services). Individual items include a `Status` field where applicable.

### Cleanup / Debloat JSON

`Cleanup` and `Debloat` return a simpler structure focused on what action was taken and its result.

```json
{
  "Tool": "RackStack",
  "Version": "1.23.0",
  "Action": "Cleanup",
  "Hostname": "SERVER01",
  "Timestamp": "2026-03-13T14:35:00Z",
  "Profile": "Standard",
  "Status": "Success",
  "Summary": {
    "SpaceRecoveredMB": 2480,
    "ItemsCleaned": 14
  }
}
```

For Debloat:

```json
{
  "Tool": "RackStack",
  "Version": "1.23.0",
  "Action": "Debloat",
  "Hostname": "SERVER01",
  "Timestamp": "2026-03-13T14:40:00Z",
  "Profile": "Standard",
  "Status": "Success",
  "Summary": {
    "AppsRemoved": 8,
    "ServicesDisabled": 3,
    "TasksDisabled": 5
  }
}
```

### Inventory JSON

`Inventory` returns a comprehensive server profile for CMDB/asset management systems.

```json
{
  "Tool": "RackStack",
  "Version": "1.25.0",
  "Action": "Inventory",
  "Inventory": {
    "Timestamp": "2026-03-13T14:30:00Z",
    "Hostname": "SERVER01",
    "System": {
      "Domain": "contoso.local",
      "PartOfDomain": true,
      "Manufacturer": "Dell Inc.",
      "Model": "PowerEdge R750",
      "SerialNumber": "ABC1234",
      "BIOSVersion": "2.18.1",
      "Motherboard": "Dell Inc. 0WMJR0"
    },
    "OS": {
      "Caption": "Microsoft Windows Server 2022 Datacenter",
      "Version": "10.0.20348",
      "Build": "20348",
      "Arch": "64-bit"
    },
    "CPU": {
      "Name": "Intel Xeon Gold 6338",
      "Cores": 32,
      "LogicalCores": 64
    },
    "MemoryGB": 256.0,
    "Disks": [
      { "Number": 0, "FriendlyName": "PERC H755", "SizeGB": 893.1, "BusType": "RAID" }
    ],
    "Volumes": [
      { "Drive": "C:", "Label": "System", "FileSystem": "NTFS", "SizeGB": 237.0, "FreeGB": 82.4 },
      { "Drive": "D:", "Label": "Data", "FileSystem": "ReFS", "SizeGB": 1862.6, "FreeGB": 945.2 }
    ],
    "NetworkAdapters": [
      {
        "Name": "Management",
        "Status": "Up",
        "MacAddress": "00-50-56-AB-CD-EF",
        "Speed": "10 Gbps",
        "IPv4": ["10.0.1.50/24"],
        "DNS": ["10.0.1.1", "10.0.1.2"]
      }
    ],
    "Roles": {
      "IsServer": true,
      "HyperV": true,
      "FailoverClustering": true,
      "MPIO": true
    },
    "InstalledFeatures": ["Hyper-V", "Failover-Clustering", "Multipath-IO", "RSAT-Clustering"],
    "Licensing": { "Activated": true, "Edition": "Windows Server 2022 Datacenter" },
    "RemoteAccess": { "RDP": "Enabled", "WinRM": "Running" },
    "Firewall": { "Domain": true, "Private": true, "Public": true },
    "Timezone": "Eastern Standard Time",
    "PowerPlan": "High Performance",
    "UptimeDays": 14.3
  }
}
```

### DriftCheck JSON

**Compare mode** -- when `-Config` is provided:

```json
{
  "Tool": "RackStack",
  "Version": "1.27.0",
  "Action": "DriftCheck",
  "Hostname": "SERVER01",
  "Baseline": "C:\\baselines\\server01-baseline.json",
  "Checks": [
    { "Setting": "Hostname", "Expected": "SERVER01", "Current": "SERVER01", "Match": true },
    { "Setting": "Timezone", "Expected": "Eastern Standard Time", "Current": "Pacific Standard Time", "Match": false },
    { "Setting": "PowerPlan", "Expected": "High Performance", "Current": "Balanced", "Match": false },
    { "Setting": "RDP", "Expected": "Enabled", "Current": "Enabled", "Match": true }
  ],
  "DriftCount": 2,
  "Status": "Drifted"
}
```

The `Status` field is `Clean` when all checks match, or `Drifted` when any setting has changed. `DriftCount` gives the total number of mismatches.

**Capture mode** -- when no `-Config` is provided:

```json
{
  "Tool": "RackStack",
  "Version": "1.27.0",
  "Action": "DriftCheck",
  "Mode": "Capture",
  "Hostname": "SERVER01",
  "Baseline": { ... },
  "SavedTo": "C:\\Users\\admin\\.rackstackconfig\\baselines\\SERVER01_2026-03-13_143000.json"
}
```

The `Baseline` field contains the full captured state (same structure as a saved baseline file). `SavedTo` is the path where the baseline was written.

### Snapshot JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.28.0",
  "Action": "Snapshot",
  "Snapshot": {
    "Hostname": "SERVER01",
    "Timestamp": "2026-03-13T14:30:00",
    "CPUPercent": 12.4,
    "MemoryTotalMB": 65536,
    "MemoryFreeMB": 26214,
    "MemoryUsedPercent": 60.0,
    "Disks": [
      { "Drive": "C:", "TotalGB": 237.0, "FreeGB": 82.4, "UsedPercent": 65.2 },
      { "Drive": "D:", "TotalGB": 931.5, "FreeGB": 45.1, "UsedPercent": 95.2 }
    ],
    "Network": [
      { "Name": "Management", "BytesSent": 1234567890, "BytesReceived": 9876543210, "InErrors": 0, "OutErrors": 0 }
    ]
  },
  "SavedTo": "C:\\Users\\admin\\.rackstackconfig\\metrics\\SERVER01_20260313_143000.json"
}
```

### Compliance JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.29.0",
  "Action": "Compliance",
  "Hostname": "SERVER01",
  "Timestamp": "2026-03-13T14:30:00",
  "Health": {
    "Hostname": "SERVER01",
    "Health": "Warning",
    "Issues": 1,
    "Sections": { ... }
  },
  "Readiness": {
    "Score": 87,
    "Passed": 13,
    "Total": 15,
    "Checks": [
      { "Category": "Identity", "Name": "Hostname", "Value": "SERVER01", "Status": "OK" },
      { "Category": "Remote Access", "Name": "RDP", "Value": "Enabled", "Status": "OK" },
      { "Category": "System", "Name": "Power Plan", "Value": "Balanced", "Status": "Warn" },
      { "Category": "Security", "Name": "Defender Real-Time", "Value": "DISABLED", "Status": "Fail" }
    ]
  },
  "Drift": {
    "Baseline": "C:\\baselines\\server01.json",
    "DriftCount": 2,
    "Checks": [
      { "Setting": "Timezone", "Expected": "Eastern Standard Time", "Current": "Pacific Standard Time", "Match": false }
    ]
  }
}
```

The `Readiness.Score` field is a percentage (0-100). The `Drift` section is only present when `-Config` is provided. Each readiness check has a `Status` of `OK`, `Warn`, or `Fail`.

### Harden JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.30.0",
  "Action": "Harden",
  "Hostname": "SERVER01",
  "Timestamp": "2026-03-13T14:30:00",
  "Score": 72,
  "Summary": {
    "Total": 18,
    "Passed": 13,
    "Failed": 3,
    "Warnings": 1,
    "Info": 1
  },
  "Checks": [
    { "Category": "Protocol", "Name": "SMBv1", "Value": "Disabled", "Status": "Pass" },
    { "Category": "Protocol", "Name": "NTLMv1", "Value": "Allowed (Level 2)", "Status": "Fail" },
    { "Category": "Protocol", "Name": "TLS 1.0", "Value": "Disabled", "Status": "Pass" },
    { "Category": "Account", "Name": "Guest Account", "Value": "Disabled", "Status": "Pass" },
    { "Category": "Network", "Name": "Windows Firewall", "Value": "All profiles enabled", "Status": "Pass" },
    { "Category": "Network", "Name": "Admin Shares", "Value": "Enabled (default)", "Status": "Info" },
    { "Category": "Audit", "Name": "Script Block Logging", "Value": "Not configured", "Status": "Fail" },
    { "Category": "Endpoint", "Name": "Antivirus Real-Time", "Value": "Enabled", "Status": "Pass" },
    { "Category": "Services", "Name": "Remote Registry", "Value": "Stopped", "Status": "Pass" }
  ]
}
```

The `Score` field is a percentage (0-100) representing the ratio of passed checks to total checks. Each check has a `Status` of `Pass`, `Fail`, `Warn`, or `Info`. The `Summary` object provides aggregate counts. `-Tier` is ignored for this action.

### Remediate JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.31.0",
  "Action": "Remediate",
  "Hostname": "SERVER01",
  "Baseline": "C:\\baselines\\server01.json",
  "Timestamp": "2026-03-13T15:00:00",
  "Summary": {
    "Total": 4,
    "Fixed": 2,
    "Skipped": 1,
    "Failed": 0,
    "Manual": 1
  },
  "Items": [
    { "Setting": "Timezone", "Expected": "Eastern Standard Time", "Current": "Pacific Standard Time", "Action": "Fixed", "Detail": "Set timezone to Eastern Standard Time" },
    { "Setting": "PowerPlan", "Expected": "High Performance", "Current": "Balanced", "Action": "Fixed", "Detail": "Set power plan to High Performance" },
    { "Setting": "Gateway", "Expected": "10.0.0.1", "Current": "10.0.1.1", "Action": "Skipped", "Detail": "Applied with IPAddress" },
    { "Setting": "Domain", "Expected": "contoso.local", "Current": "(workgroup)", "Action": "Manual", "Detail": "Domain join requires credentials" }
  ],
  "RebootRequired": false
}
```

Each item has an `Action` of `Fixed`, `Failed`, `Skipped`, or `Manual`. The `Summary` provides aggregate counts. `RebootRequired` is `true` when hostname, domain, or feature changes were applied.

### Aggregate JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.32.0",
  "Action": "Aggregate",
  "Timestamp": "2026-03-13T16:00:00",
  "TotalReports": 10,
  "Hosts": ["SERVER01", "SERVER02", "SERVER03"],
  "ActionTypes": ["Harden", "Inventory"],
  "Aggregations": {
    "Harden": {
      "Count": 5,
      "Hosts": ["SERVER01", "SERVER02", "SERVER03"],
      "ScoreAvg": 72.4,
      "ScoreMin": 55.0,
      "ScoreMax": 90.0,
      "CommonFailures": [
        { "Check": "Protocol: SMBv1 Disabled", "FailCount": 4 },
        { "Check": "Audit: Script Block Logging", "FailCount": 3 }
      ]
    },
    "Inventory": {
      "Count": 5,
      "Hosts": ["SERVER01", "SERVER02", "SERVER03"],
      "OSDistribution": [
        { "OS": "Microsoft Windows Server 2022 Standard", "Count": 3 },
        { "OS": "Microsoft Windows Server 2019 Standard", "Count": 2 }
      ],
      "DomainDistribution": [{ "Domain": "contoso.local", "Count": 5 }],
      "RoleDistribution": [{ "Role": "Hyper-V", "Count": 4 }]
    }
  }
}
```

Each action type has its own aggregation keys. Reports from unknown action types still appear in the output with basic count/host data.

### Compare JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.32.0",
  "Action": "Compare",
  "Timestamp": "2026-03-13T16:30:00",
  "HostA": "SERVER01",
  "HostB": "SERVER02",
  "CompareType": "Inventory",
  "Summary": { "Total": 12, "Matched": 9, "Different": 3 },
  "Differences": [
    { "Property": "OS", "HostA": "Server 2022 Standard", "HostB": "Server 2022 Datacenter", "Match": false },
    { "Property": "Domain", "HostA": "contoso.local", "HostB": "contoso.local", "Match": true },
    { "Property": "CPU Cores", "HostA": "24", "HostB": "16", "Match": false }
  ]
}
```

For Snapshot comparisons, each difference item includes a `Delta` field showing the numeric difference (HostB - HostA). The `CompareType` field indicates which action type was being compared (Inventory, Snapshot, Harden, etc.).

### Export JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.38.0",
  "Action": "Export",
  "Hostname": "SERVER01",
  "Timestamp": "2026-03-13T17:00:00",
  "Sections": ["Health", "Inventory", "Hardening", "Snapshot", "Certificates", "ListeningPorts", "Software", "Uptime", "Services", "Events", "Network"],
  "Health": { "OverallHealth": "OK", "IssueCount": 0 },
  "Inventory": { "OS": { "Caption": "..." }, "CPU": { "Cores": 24 }, "MemoryGB": 128 },
  "Hardening": { "Score": 72, "Total": 18, "Passed": 13, "Failed": 3, "Warnings": 1, "Info": 1, "Checks": [...] },
  "Snapshot": { "CPUPercent": 45.2, "MemoryUsedPercent": 63.4, "Disks": [...] },
  "Certificates": { "Total": 42, "Expired": 1, "Critical": 0, "Items": [...] },
  "ListeningPorts": { "Count": 18, "Ports": [...] },
  "Software": { "Count": 35, "Items": [...] },
  "Uptime": { "LastBoot": "2026-03-01T08:15:00", "Days": 12.36, "Display": "12d 8h 45m", "Status": "OK", "Reboots": { "Total": 3, "Unexpected": 0, "Events": [...] } },
  "Services": { "Total": 13, "Running": 11, "Stopped": 2, "Misconfigured": 1, "Items": [...] },
  "Events": { "TimeWindowHours": 24, "Critical": 0, "Error": 12, "TopSources": [...], "Items": [...] },
  "Network": { "Total": 4, "Up": 3, "Down": 1, "NICErrors": 0, "Adapters": [...] }
}
```

The `Sections` array lists which sections were included. When using `-Config` to filter, only the requested section keys appear in the JSON. Each section matches the format of its corresponding standalone action (ServiceAudit, EventAudit, NetInfo, etc.).

### Trend JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.33.0",
  "Action": "Trend",
  "Timestamp": "2026-03-13T17:30:00",
  "Hostname": "SERVER01",
  "TimeRange": { "Start": "2026-03-01T08:00:00", "End": "2026-03-13T14:30:00", "Snapshots": 24 },
  "CPU": { "Avg": 45.2, "Min": 12.0, "Max": 88.5, "First": 30.0, "Last": 55.0, "Direction": "Rising" },
  "Memory": { "Avg": 63.4, "Min": 55.0, "Max": 72.0, "First": 58.0, "Last": 68.0, "Direction": "Rising" },
  "Disks": [
    { "Drive": "C:", "Avg": 62.1, "Min": 60.0, "Max": 65.0, "First": 60.0, "Last": 65.0, "Direction": "Stable" }
  ]
}
```

Direction values: `Rising` (last - first > 5%), `Falling` (first - last > 5%), `Stable` (within 5%). Requires at least 2 snapshot files.

### CertCheck JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.34.0",
  "Action": "CertCheck",
  "Timestamp": "2026-03-13T18:00:00",
  "Hostname": "SERVER01",
  "Summary": {
    "Total": 47,
    "Expired": 1,
    "Critical": 0,
    "Warning": 2,
    "Expiring": 5,
    "Valid": 39
  },
  "Certificates": [
    {
      "Store": "Personal (My)",
      "Subject": "CN=server01.contoso.com",
      "Thumbprint": "A1B2C3D4E5F6...",
      "Expires": "2026-04-01",
      "DaysLeft": 19,
      "Status": "Warning"
    }
  ]
}
```

Status values: `Expired` (past due), `Critical` (≤7 days), `Warning` (≤30 days), `Expiring` (≤90 days), `Valid` (>90 days). Scans 5 stores: Personal (My), Trusted Root CA, Intermediate CA, Web Hosting, Remote Desktop.

### ReportHTML JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.34.0",
  "Action": "ReportHTML",
  "Timestamp": "2026-03-13T18:00:00",
  "Hostname": "SERVER01",
  "ReportType": "Health",
  "OutputPath": "C:\\Users\\Admin\\Desktop\\HealthReport_20260313_180000.html",
  "Generated": true,
  "FileSizeKB": 42.5
}
```

The `Generated` flag indicates whether the HTML file was successfully created. `ReportType` matches the `-Config` parameter value (Health, Readiness, or Trend).

### ListeningPorts JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.35.0",
  "Action": "ListeningPorts",
  "Timestamp": "2026-03-13T19:00:00",
  "Hostname": "SERVER01",
  "Summary": {
    "TotalEndpoints": 24,
    "UniquePorts": 18
  },
  "Ports": [
    { "Port": 80, "Address": "0.0.0.0", "Process": "httpd", "PID": 1234, "Service": "HTTP" },
    { "Port": 443, "Address": "0.0.0.0", "Process": "httpd", "PID": 1234, "Service": "HTTPS" },
    { "Port": 3389, "Address": "0.0.0.0", "Process": "svchost", "PID": 456, "Service": "RDP" },
    { "Port": 5985, "Address": "0.0.0.0", "Process": "svchost", "PID": 789, "Service": "WinRM" }
  ]
}
```

Well-known service labels: SSH (22), DNS (53), HTTP (80), RPC (135), NetBIOS (139), LDAP (389), HTTPS (443), SMB (445), LDAPS (636), MSSQL (1433), iSCSI (3260), RDP (3389), WinRM (5985), WinRM-S (5986).

### SoftwareList JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.35.0",
  "Action": "SoftwareList",
  "Timestamp": "2026-03-13T19:00:00",
  "Hostname": "SERVER01",
  "Count": 47,
  "Software": [
    {
      "Name": "Microsoft Visual C++ 2019 Redistributable",
      "Version": "14.29.30133",
      "Publisher": "Microsoft Corporation",
      "InstallDate": "2025-06-15",
      "SizeMB": 24.3
    }
  ]
}
```

Scans both 64-bit and 32-bit (Wow6432Node) registry hives. Entries are deduplicated by name+version and sorted alphabetically.

### Uptime JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.35.0",
  "Action": "Uptime",
  "Timestamp": "2026-03-13T19:00:00",
  "Hostname": "SERVER01",
  "LastBoot": "2026-02-27T03:15:00",
  "Uptime": {
    "Days": 14.66,
    "Display": "14d 15h 45m",
    "Status": "OK"
  },
  "RebootHistory": {
    "Total": 5,
    "Unexpected": 1,
    "Events": [
      { "Time": "2026-02-27T03:12:00", "Type": "Planned", "Reason": "The process ... initiated the restart..." },
      { "Time": "2026-01-15T02:30:00", "Type": "Unexpected", "Reason": "Unexpected shutdown (crash/power loss)" }
    ]
  }
}
```

Status values: `OK` (< 30 days), `Warning` (30-59 days), `Critical` (60+ days). Events include up to 20 planned restarts (Event ID 1074) and 10 unexpected shutdowns (Event ID 6008).

### ServiceAudit JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.37.0",
  "Action": "ServiceAudit",
  "Timestamp": "2026-03-13T19:30:00",
  "Hostname": "SERVER01",
  "Summary": {
    "Total": 13,
    "Running": 11,
    "Stopped": 2,
    "Misconfigured": 1
  },
  "Services": [
    { "Name": "vmms", "DisplayName": "Hyper-V Virtual Machine Management", "Status": "Running", "StartType": "Auto", "Health": "OK" },
    { "Name": "ClusSvc", "DisplayName": "Cluster Service", "Status": "Stopped", "StartType": "Auto", "Health": "FAIL" },
    { "Name": "NTDS", "DisplayName": "Active Directory Domain Services", "Status": "Stopped", "StartType": "Disabled", "Health": "Disabled" }
  ]
}
```

Health values: `OK` (Running), `FAIL` (Stopped + Auto start type = misconfigured), `Stopped` (Stopped + Manual), `Disabled`. The process exits with code 1 if `Misconfigured > 0`.

### EventAudit JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.37.0",
  "Action": "EventAudit",
  "Timestamp": "2026-03-13T19:30:00",
  "Hostname": "SERVER01",
  "TimeWindowHours": 24,
  "Summary": {
    "Critical": 0,
    "Error": 12
  },
  "TopSources": [
    { "Log": "System", "Source": "Schannel", "Count": 5 },
    { "Log": "Application", "Source": "VSS", "Count": 3 }
  ],
  "Events": [
    { "Time": "2026-03-13T18:45:00", "Log": "System", "Level": "Error", "EventId": 36887, "Source": "Schannel", "Message": "A fatal alert was received from the remote endpoint..." }
  ]
}
```

Queries System and Application logs for Level 1 (Critical) and Level 2 (Error) events. Up to 25 events per level per log. `TopSources` groups errors by ProviderName sorted by count.

### NetInfo JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.37.0",
  "Action": "NetInfo",
  "Timestamp": "2026-03-13T19:30:00",
  "Hostname": "SERVER01",
  "Summary": {
    "Total": 4,
    "Up": 3,
    "Down": 1,
    "NICErrors": 0
  },
  "Adapters": [
    {
      "Name": "Management",
      "Description": "Intel(R) Ethernet Converged Network Adapter X710",
      "Status": "Up",
      "MacAddress": "00-1A-2B-3C-4D-5E",
      "Speed": "10 Gbps",
      "IPv4": ["10.0.1.50/24"],
      "Gateway": "10.0.1.1",
      "DNS": ["10.0.1.10", "10.0.1.11"],
      "VlanID": 100,
      "InErrors": 0,
      "OutErrors": 0
    }
  ]
}
```

Each adapter includes IPv4 addresses with CIDR prefix length, default gateway, DNS servers, VLAN ID (if configured), and NIC error counters.

### ScheduledExport JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.39.0",
  "Action": "ScheduledExport",
  "SubAction": "Status",
  "Timestamp": "2026-03-13T14:00:00",
  "Hostname": "SERVER01",
  "Status": {
    "Registered": true,
    "TaskName": "\\RackStack\\RackStack-ScheduledExport",
    "State": "Ready",
    "Description": "RackStack Scheduled Export (Daily) - Output: C:\\Exports",
    "LastRun": "2026-03-13T02:00:05",
    "LastResult": 0,
    "NextRun": "2026-03-14T02:00:00"
  }
}
```

The `SubAction` field indicates which sub-command was executed (`Register`, `Unregister`, or `Status`). The Register response includes a `Config` object with OutputDir, Frequency, and Sections. The Unregister response includes a `Success` boolean.

### ValidateConfig JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.39.0",
  "Action": "ValidateConfig",
  "Timestamp": "2026-03-13T14:00:00",
  "Hostname": "SERVER01",
  "File": "C:\\Configs\\server01.json",
  "Valid": false,
  "Errors": [
    "IPAddress '999.1.1.1' is not a valid IPv4 address.",
    "Gateway is set but IPAddress is missing. Both are required for network configuration."
  ],
  "Warnings": [
    "Hostname is not set. Server will keep its current name."
  ],
  "Summary": {
    "ConfigType": "VM",
    "Hostname": "(not set)",
    "ActiveSteps": 5
  }
}
```

`Valid` is `true` when no errors (warnings are OK), `false` when errors exist. `ActiveSteps` counts non-null, non-false settings that map to batch execution steps.

### Watch JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.40.0",
  "Action": "Watch",
  "Timestamp": "2026-03-13T14:00:00",
  "Hostname": "SERVER01",
  "Status": "ALERT",
  "AlertCount": 2,
  "OKCount": 5,
  "Checks": [
    { "Category": "CPU", "Check": "CPU usage", "Value": 42.1, "Threshold": 90, "Unit": "%", "Status": "OK" },
    { "Category": "Disk", "Check": "C: usage", "Value": 97.2, "Threshold": 95, "Unit": "%", "Status": "ALERT" },
    { "Category": "Certificates", "Check": "Certs expiring within 7 days", "Value": 1, "Threshold": 0, "Unit": "certs", "Status": "ALERT" }
  ]
}
```

`Status` is `OK` when all checks pass, `ALERT` when any threshold is breached. Exit code mirrors status: 0 for OK, 1 for ALERT.

### Query JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.40.0",
  "Action": "Query",
  "Timestamp": "2026-03-13T14:00:00",
  "Hostname": "SERVER01",
  "Query": "ListeningPorts.LocalPort=3389",
  "TotalReports": 50,
  "MatchCount": 12,
  "Matches": [
    { "Hostname": "HV01", "Timestamp": "2026-03-13T02:00:00", "MatchedValue": "3389" },
    { "Hostname": "HV02", "Timestamp": "2026-03-13T02:00:00", "MatchedValue": "3389" }
  ]
}
```

`TotalReports` is the number of valid JSON files scanned. `MatchCount` is how many matched the query. Each match includes the hostname and the specific value that matched.

### Diff JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.41.0",
  "Action": "Diff",
  "Timestamp": "2026-03-13T16:00:00",
  "Hostname": "SERVER01",
  "TimestampOld": "2026-03-01T02:00:00",
  "TimestampNew": "2026-03-13T02:00:00",
  "TotalChanges": 5,
  "ChangedSections": ["Software", "ListeningPorts", "Hardening"],
  "Changes": {
    "Software": {
      "Added": [{ "Name": "7-Zip 24.09" }],
      "Removed": [{ "Name": "7-Zip 23.01" }],
      "Changed": [{ "Name": "Chrome", "Version": { "Old": "122.0", "New": "123.0" } }]
    },
    "ListeningPorts": {
      "Added": [{ "LocalPort": "8443" }],
      "Removed": [],
      "Changed": []
    },
    "Hardening": {
      "ScoreOld": 72,
      "ScoreNew": 78,
      "ScoreDelta": 6
    }
  }
}
```

`TotalChanges` is the sum of all individual changes across all sections. `ChangedSections` lists only sections with differences. Array-based sections (Software, ListeningPorts, Services, Certificates, Network) have `Added`, `Removed`, and `Changed` arrays. Scalar sections (Hardening, Health, Uptime) have section-specific fields.

### Baseline JSON (Save)

```json
{
  "Tool": "RackStack",
  "Version": "1.41.0",
  "Action": "Baseline",
  "SubAction": "Save",
  "Timestamp": "2026-03-13T16:00:00",
  "Hostname": "SERVER01",
  "Path": "C:\\baselines\\SERVER01_baseline_20260313_160000.json",
  "Sections": ["Health", "Inventory", "Hardening", "Snapshot", "Certificates", "ListeningPorts", "Software", "Uptime", "Services", "Events", "Network"]
}
```

### Baseline JSON (Status)

```json
{
  "Tool": "RackStack",
  "Version": "1.41.0",
  "Action": "Baseline",
  "SubAction": "Status",
  "Timestamp": "2026-03-13T16:00:00",
  "Hostname": "SERVER01",
  "HasBaseline": true,
  "Path": "C:\\baselines\\SERVER01_baseline_20260313_140000.json"
}
```

`HasBaseline` is `true` when a baseline file exists for the current hostname, `false` otherwise. `Path` is `null` when no baseline exists.

### Alert JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.42.0",
  "Action": "Alert",
  "Mode": "Watch",
  "Timestamp": "2026-03-13T18:00:00",
  "Hostname": "SERVER01",
  "Triggered": true,
  "AlertCount": 2,
  "ChannelResults": [
    { "Channel": "Webhook", "Success": true, "Error": null },
    { "Channel": "Email", "Success": true, "Error": null },
    { "Channel": "EventLog", "Success": false, "Error": "Access denied" }
  ]
}
```

`Triggered` is `true` when alerts were detected and notifications dispatched. `Mode` is the detection mode used (`Watch`, `Diff`, or `Test`). `ChannelResults` shows per-channel delivery status. Exit code 1 if any channel delivery failed.

### FleetScan JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.42.0",
  "Action": "FleetScan",
  "Timestamp": "2026-03-13T18:00:00",
  "Hostname": "ORCHESTRATOR01",
  "TargetAction": "Watch",
  "TotalTargets": 3,
  "Succeeded": 2,
  "Failed": 1,
  "TimedOut": 0,
  "Results": [
    { "Hostname": "SERVER01", "Status": "Success", "ExitCode": 0, "Duration": 12.3, "Error": null, "Result": { ... } },
    { "Hostname": "SERVER02", "Status": "Success", "ExitCode": 0, "Duration": 8.1, "Error": null, "Result": { ... } },
    { "Hostname": "SERVER03", "Status": "Failed", "ExitCode": 99, "Duration": 5.2, "Error": "WinRM connection refused", "Result": null }
  ],
  "OutputPath": "C:\\fleet-results\\fleet_Watch_20260313_180000.json"
}
```

`TargetAction` is the action that was run on each target. `Results` contains per-host status, exit code, duration, and the parsed JSON result from each target. `OutputPath` is present when `OutputDir` was configured. Exit code 1 if any target failed or timed out.

### PatchStatus JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.43.0",
  "Action": "PatchStatus",
  "Timestamp": "2026-03-13T20:00:00",
  "Hostname": "SERVER01",
  "LastPatch": { "KBID": "KB5034441", "InstalledOn": "2026-02-28", "DaysSince": 13 },
  "PatchCurrency": "OK",
  "PendingReboot": false,
  "UpdateService": { "Status": "Running", "StartType": "Automatic" },
  "RecentUpdates": [
    { "Title": "2026-02 Cumulative Update", "Date": "2026-02-28T10:00:00", "Result": "Succeeded", "KBID": "KB5034441" }
  ],
  "Summary": { "TotalRecent": 15, "Succeeded": 14, "Failed": 1, "DaysSinceLastPatch": 13 }
}
```

`PatchCurrency` values: `OK` (0-30 days), `Warning` (31-60), `Critical` (61+), `Unknown`. Exit code 1 when `Critical` or `PendingReboot` is true.

### UserAudit JSON

```json
{
  "Tool": "RackStack",
  "Version": "1.43.0",
  "Action": "UserAudit",
  "Timestamp": "2026-03-13T20:00:00",
  "Hostname": "SERVER01",
  "Summary": { "Total": 5, "Enabled": 3, "Disabled": 2, "Issues": 1, "Administrators": 2 },
  "Accounts": [
    {
      "Name": "Administrator",
      "Enabled": false,
      "PasswordLastSet": "2025-01-15T10:00:00",
      "PasswordAgeDays": 422,
      "LastLogon": null,
      "LastLogonDays": null,
      "PasswordExpires": "Never",
      "IsAdmin": true,
      "Flags": ["OLD PWD", "NO LOGIN"]
    }
  ]
}
```

`Issues` counts accounts with any flag set. Exit code 1 when `Issues > 0`. Flags: `OLD PWD`, `AGING`, `EXPIRED`, `STALE`, `NO LOGIN`.

### Parsing JSON in PowerShell

Pipe the output directly to `ConvertFrom-Json` for object access:

```powershell
$result = .\RackStack.exe -Action HealthCheck -OutputFormat JSON -Silent | ConvertFrom-Json
$result.Sections.Disks | Where-Object { $_.FreePercent -lt 10 } | Format-Table Drive, FreeGB, Status
```

Check for issues across a fleet:

```powershell
$servers = @("SERVER01", "SERVER02", "SERVER03")
$reports = Invoke-Command -ComputerName $servers -ScriptBlock {
    C:\Temp\RackStack\RackStack.exe -Action HealthCheck -OutputFormat JSON -Silent | ConvertFrom-Json
}
$reports | Where-Object { $_.Health -ne "OK" } | Select-Object Hostname, Health, Issues
```

### Ansible Playbook with JSON Parsing

```yaml
- name: Health check fleet with JSON output
  hosts: windows_servers
  tasks:
    - name: Run RackStack health check (JSON)
      win_shell: |
        C:\Temp\RackStack\RackStack.exe -Action HealthCheck -OutputFormat JSON -Silent
      register: rackstack_raw
      failed_when: rackstack_raw.rc != 0

    - name: Parse JSON output
      set_fact:
        health_report: "{{ rackstack_raw.stdout | from_json }}"

    - name: Flag unhealthy servers
      debug:
        msg: "{{ inventory_hostname }} is {{ health_report.Health }} with {{ health_report.Issues }} issue(s)"
      when: health_report.Health != "OK"

    - name: Collect low-disk warnings
      set_fact:
        low_disks: "{{ health_report.Sections.Disks | selectattr('Status', 'equalto', 'Warning') | list }}"

    - name: Report low disk space
      debug:
        msg: "{{ inventory_hostname }} drive {{ item.Drive }} has {{ item.FreeGB }}GB free ({{ item.FreePercent }}%)"
      loop: "{{ low_disks }}"
      when: low_disks | length > 0
```

### Output Format Reference

| Value | Behavior |
|-------|----------|
| `Console` | Human-readable tables with color and box-drawing (default) |
| `JSON` | Single JSON object on stdout, no decorative output |

`-OutputFormat` applies to all actions. If omitted, `Console` is used. The parameter has no effect on exit codes or transcript logging -- both work the same regardless of output format.

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error |

### Checking exit codes

**PowerShell:**

```powershell
.\RackStack.exe -Action HealthCheck -Silent
if ($LASTEXITCODE -ne 0) {
    Write-Error "RackStack failed with exit code $LASTEXITCODE"
}
```

**Bash (WSL / Linux remoting):**

```bash
./RackStack.exe -Action HealthCheck -Silent
if [ $? -ne 0 ]; then
    echo "RackStack failed"
fi
```

**Ansible:**

```yaml
- name: Run RackStack health check
  win_shell: |
    C:\Temp\RackStack\RackStack.exe -Action HealthCheck -Silent
  register: rackstack_result
  failed_when: rackstack_result.rc != 0
```

---

## Bootstrap Installer

`Install-RackStack.ps1` downloads the latest release from GitHub and optionally runs it -- all in one command. No pre-installation required.

**One-liner (downloads + runs QuickScan):**

```powershell
irm https://raw.githubusercontent.com/TheAbider/RackStack/master/Install-RackStack.ps1 | iex
```

**With parameters:**

```powershell
$installer = [scriptblock]::Create((irm https://raw.githubusercontent.com/TheAbider/RackStack/master/Install-RackStack.ps1))
& $installer -Action Cleanup -Tier Aggressive -Silent
```

### Installer Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `-Action` | `QuickScan` | CLI action to run after download |
| `-Tier` | `Standard` | Profile tier: `Light`, `Standard`, `Aggressive` |
| `-Silent` | `$false` | Auto-confirm all prompts |
| `-InstallPath` | `C:\Temp\RackStack` | Where to save `RackStack.exe` |
| `-NoRun` | `$false` | Download only, do not execute |

The installer checks the GitHub API for the latest release, skips the download if the local copy is already up to date, and passes through all CLI parameters to the exe.

---

## Integration Examples

### Ansible Playbook

```yaml
- name: Deploy and run RackStack
  hosts: windows_servers
  tasks:
    - name: Download RackStack
      win_shell: |
        irm https://raw.githubusercontent.com/TheAbider/RackStack/master/Install-RackStack.ps1 | iex
      args:
        creates: C:\Temp\RackStack\RackStack.exe

    - name: Run disk cleanup
      win_shell: |
        C:\Temp\RackStack\RackStack.exe -Action Cleanup -Tier Standard -Silent
      register: cleanup_result
      failed_when: cleanup_result.rc != 0

    - name: Run debloat
      win_shell: |
        C:\Temp\RackStack\RackStack.exe -Action Debloat -Tier Standard -Silent
      register: debloat_result
      failed_when: debloat_result.rc != 0
```

### PowerShell Remoting

```powershell
$servers = @("SERVER01", "SERVER02", "SERVER03")

Invoke-Command -ComputerName $servers -ScriptBlock {
    # Download if not present
    if (-not (Test-Path "C:\Temp\RackStack\RackStack.exe")) {
        irm https://raw.githubusercontent.com/TheAbider/RackStack/master/Install-RackStack.ps1 | iex
    }

    # Run cleanup
    $proc = Start-Process -FilePath "C:\Temp\RackStack\RackStack.exe" `
        -ArgumentList "-Action", "Cleanup", "-Tier", "Standard", "-Silent" `
        -Wait -PassThru -NoNewWindow
    if ($proc.ExitCode -ne 0) {
        throw "RackStack cleanup failed on $env:COMPUTERNAME (exit code $($proc.ExitCode))"
    }
}
```

### Scheduled Task

```powershell
$action = New-ScheduledTaskAction `
    -Execute "C:\Temp\RackStack\RackStack.exe" `
    -Argument "-Action Cleanup -Tier Light -Silent"

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 2am

$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

Register-ScheduledTask `
    -TaskName "RackStack Weekly Cleanup" `
    -Action $action `
    -Trigger $trigger `
    -Principal $principal `
    -Description "Automated weekly disk cleanup via RackStack"
```

### Group Policy Startup Script

1. Copy `RackStack.exe` to a network share accessible by computer accounts (e.g., `\\dc01\NETLOGON\RackStack\`)
2. Create a wrapper script `Run-RackStack.ps1`:

```powershell
$exePath = "\\dc01\NETLOGON\RackStack\RackStack.exe"
$localPath = "C:\Temp\RackStack\RackStack.exe"

# Copy to local disk (required for exe execution)
if (-not (Test-Path "C:\Temp\RackStack")) {
    New-Item -Path "C:\Temp\RackStack" -ItemType Directory -Force | Out-Null
}
Copy-Item -Path $exePath -Destination $localPath -Force

# Run cleanup
Start-Process -FilePath $localPath -ArgumentList "-Action Cleanup -Tier Light -Silent" -Wait -NoNewWindow
```

3. Assign the script via **Computer Configuration > Policies > Windows Settings > Scripts > Startup**

---

## Error Codes

When an error occurs, RackStack displays a structured error code in the format **RS-XXXX** along with a description and wiki link. These codes are consistent between interactive and CLI mode.

See the [Error Codes](Error-Codes) reference for the full list and resolution steps.

---

## Transcript Logs

CLI mode writes a full transcript log to `C:\Temp\` (configurable via `rackstack.config.json` TempPath setting). Log files are named:

```
RackStackConfig_<HOSTNAME>_<TIMESTAMP>.log
```

Logs are automatically cleaned up after 30 days, with a 500 MB directory size cap.

These transcripts capture all console output and are useful for post-run review, auditing, and troubleshooting failed runs. To review the most recent log:

```powershell
Get-ChildItem C:\Temp\RackStackConfig_*.log | Sort-Object LastWriteTime -Descending | Select-Object -First 1 | Get-Content
```

---

## v1.80.0+ Infrastructure Audit Actions

These actions were added in v1.80.0 for storage, network, and system diagnostics. All support `-OutputFormat JSON`.

### DiskLatencyAudit

Checks physical disk read/write latency and queue lengths. Flags >10ms (warning) or >20ms (critical).

```powershell
.\RackStack.exe -Action DiskLatencyAudit
.\RackStack.exe -Action DiskLatencyAudit -OutputFormat JSON
```

### NICOffloadAudit

Inventories NIC offload settings (RSS, VMQ, RDMA, RSC, checksum offload, LSO) per physical adapter. Flags disabled RSS.

```powershell
.\RackStack.exe -Action NICOffloadAudit
```

### StorageTimeoutAudit

Checks disk timeout, iSCSI MaxRequestHoldTime/LinkDownTime, MPIO PDORemovePeriod, and StorPort IoTimeout. Flags low values that cause BSODs during SAN maintenance.

```powershell
.\RackStack.exe -Action StorageTimeoutAudit
```

### EventLogCapacityAudit

Checks event log sizes, capacity utilization, and retention mode for critical logs (Application, System, Security, Setup, Hyper-V). Flags logs near 90% capacity and Retain mode logs that stop recording when full.

```powershell
.\RackStack.exe -Action EventLogCapacityAudit
```

### TcpSettingsAudit

Checks TCP auto-tuning level, chimney offload, congestion provider, ECN, RFC 1323 timestamps, RSS adapter count, and dynamic port range.

```powershell
.\RackStack.exe -Action TcpSettingsAudit
```

### WinRMAudit

Checks WinRM service status, listeners (HTTP/HTTPS), auth methods (Basic/Kerberos/Negotiate/CredSSP), trusted hosts, and encryption. Flags Basic auth, wildcard trusted hosts, and unencrypted transport.

```powershell
.\RackStack.exe -Action WinRMAudit
```

### ClusterHealthScore

Computes a unified 0-100 health score for failover clusters by aggregating node health, resource health, CSV health, and quorum health. Returns letter grade (A+ to F).

```powershell
.\RackStack.exe -Action ClusterHealthScore
.\RackStack.exe -Action ClusterHealthScore -OutputFormat JSON
```

### VMInventoryExport

Comprehensive VM inventory: state, CPU, memory, disks, NICs, checkpoints, replication state. JSON output includes full per-VM detail.

```powershell
.\RackStack.exe -Action VMInventoryExport -OutputFormat JSON > inventory.json
```

### VMSnapshotAudit

Per-VM checkpoint health: count, age (oldest/newest), estimated AVHD size. Flags checkpoints >7 days and VMs with >5 deep checkpoint trees.

```powershell
.\RackStack.exe -Action VMSnapshotAudit
```

### StorageHealthScore

Unified 0-100 storage health score: disk health (40pts), volume capacity (30pts), disk latency (20pts), MPIO path redundancy (10pts). Letter grade (A+ to F). Pairs with `ClusterHealthScore`.

```powershell
.\RackStack.exe -Action StorageHealthScore
.\RackStack.exe -Action StorageHealthScore -OutputFormat JSON
```

### SMBConnectionAudit

Reports active SMB sessions, open files, and non-system shares.

```powershell
.\RackStack.exe -Action SMBConnectionAudit
```

### VolumeLabelAudit

Lists all fixed volumes with labels and flags unlabeled non-C: drives.

```powershell
.\RackStack.exe -Action VolumeLabelAudit
```

### HealthDashboard

All-in-one monitoring endpoint — CPU, memory, disk, uptime, reboot status, events, certificates, Hyper-V in a single JSON call. The one action your monitoring system needs.

```powershell
.\RackStack.exe -Action HealthDashboard -OutputFormat JSON
```

### SCCMClientAudit

Checks SCCM/MECM client health: service status, version, cache, last policy, management point.

```powershell
.\RackStack.exe -Action SCCMClientAudit -OutputFormat JSON
```

### SCOMAgentAudit

Checks SCOM agent: service status, management group registrations, agent version.

```powershell
.\RackStack.exe -Action SCOMAgentAudit -OutputFormat JSON
```

### WACConnectivityAudit

Checks Windows Admin Center readiness: WinRM, PS Remoting, HTTPS certificates, CredSSP, WAC gateway.

```powershell
.\RackStack.exe -Action WACConnectivityAudit
```

### AzureADAudit

Checks Azure AD / Entra ID join status, tenant info, MDM/Intune enrollment, device compliance, and SSO state. No Azure modules required — uses `dsregcmd`.

```powershell
.\RackStack.exe -Action AzureADAudit -OutputFormat JSON
```

### Full Action List

### ServerScore

Unified 0-100 server health + compliance score covering CPU (15pts), memory (15pts), disk (20pts), security (20pts), events (10pts), uptime (10pts), and network (10pts). Returns a letter grade (A+ through F). The recommended single-number health indicator for fleet dashboards.

```powershell
.\RackStack.exe -Action ServerScore -OutputFormat JSON
```

### FleetReport

Reads a directory of HealthDashboard or ServerScore JSON output files and generates an aggregate fleet health summary. Shows healthy/warning/critical server counts, worst performers with scores, and common issues.

```powershell
# Point to a directory containing health JSON files from multiple servers
.\RackStack.exe -Action FleetReport -Config "C:\health-reports" -OutputFormat JSON

# Workflow: each server saves health JSON to a shared directory
.\RackStack.exe -Action HealthDashboard -OutputFormat JSON -Silent > "\\share\health\$env:COMPUTERNAME.json"
# Then aggregate from the orchestrator
.\RackStack.exe -Action FleetReport -Config "\\share\health" -OutputFormat JSON
```

**Config:** Required — path to a directory containing `.json` health report files. Exit code 1 if any server is in critical state.

### PasswordPolicy

Audits the local password policy (minimum length, complexity requirement, max/min age, history count, reversible encryption) and lockout policy (threshold, duration, reset window) via `secedit` export. Color-coded against security best practices.

```powershell
.\RackStack.exe -Action PasswordPolicy -OutputFormat JSON
```

### FirewallRuleAudit

Summarizes all Windows Firewall rules by direction and action (enabled/disabled, inbound/outbound, allow/block). Detects overly permissive inbound allow rules (any remote address + any port) and lists offenders.

```powershell
.\RackStack.exe -Action FirewallRuleAudit -OutputFormat JSON
```

### GPResultAudit

Exports and parses Group Policy results (`gpresult /X`). Shows applied computer and user GPOs, domain name, last policy refresh time, and flags access-denied GPOs. Graceful handling for non-domain-joined servers.

```powershell
.\RackStack.exe -Action GPResultAudit -OutputFormat JSON
```

### Full Action List

Run `-ListActions` to see all 189 available actions with descriptions:

```powershell
.\RackStack.exe -ListActions
.\RackStack.exe -ListActions -OutputFormat JSON
```
