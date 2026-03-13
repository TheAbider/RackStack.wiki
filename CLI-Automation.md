# CLI Automation & Headless Mode

RackStack can run without interactive menus, executing a single action and exiting with a proper exit code. This makes it suitable for automation via Ansible, RMM tools, PDQ, CI/CD pipelines, scheduled tasks, or any tool that can execute PowerShell.

Added in v1.22.0. The `-Action` parameter triggers headless mode -- no menus, no user interaction required.

---

## Quick Start

```powershell
RackStack.exe -Action <Action> [-Tier <Tier>] [-Config <path>] [-Silent]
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

Other actions (`HealthCheck`, `QuickScan`, `Batch`) ignore the `-Tier` parameter.

---

## Silent Mode

The `-Silent` switch auto-confirms all prompts and uses safe defaults. No user interaction is required.

```powershell
.\RackStack.exe -Action Cleanup -Tier Aggressive -Silent
```

This is essential for unattended automation -- without `-Silent`, some actions may pause for confirmation.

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

CLI mode writes a full transcript log to `C:\Temp\` (configurable via `defaults.json` TempPath setting). Log files are named:

```
RackStackConfig_<HOSTNAME>_<TIMESTAMP>.log
```

Logs are automatically cleaned up after 30 days, with a 500 MB directory size cap.

These transcripts capture all console output and are useful for post-run review, auditing, and troubleshooting failed runs. To review the most recent log:

```powershell
Get-ChildItem C:\Temp\RackStackConfig_*.log | Sort-Object LastWriteTime -Descending | Select-Object -First 1 | Get-Content
```
