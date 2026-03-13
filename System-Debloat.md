# System Debloat

The System Debloat module removes bloatware, disables telemetry, and optimizes services on Windows Server and Workstation systems. It offers three profiles (Light, Standard, Aggressive) with increasing levels of cleanup, automatic OS detection, hardware-aware safety checks, and full undo support for service and registry changes.

> **New in v1.22.0:** System Debloat and Optimization module.

---

## Table of Contents

- [Accessing the Module](#accessing-the-module)
- [Menu Options](#menu-options)
- [Debloat Profiles](#debloat-profiles)
- [Profile Comparison](#profile-comparison)
- [Workstation vs Server](#workstation-vs-server)
- [Debloat Analysis (Quick Scan)](#debloat-analysis-quick-scan)
- [Custom Debloat](#custom-debloat)
- [Undo Support](#undo-support)
- [CLI / Headless Mode](#cli--headless-mode)
- [Safety](#safety)

---

## Accessing the Module

**Menu path:** Tools & Utilities > `[14]` System Debloat / Optimization

On launch, the module detects the OS edition (Server vs Workstation) and displays the current mode.

---

## Menu Options

| Option | Description |
|--------|-------------|
| **[1] Workstation Debloat** | Remove AppxPackages, disable telemetry tasks, optimize services, apply registry tweaks |
| **[2] Server Debloat** | Disable telemetry tasks, remove Xbox packages, optimize services, remove optional features |
| **[3] Quick Scan** | Read-only analysis -- shows what could be removed without making any changes |
| **[4] Custom Debloat** | Toggle individual categories (AppxPackages, Services, Tasks, Registry, Features, Startup) |

After selecting option 1 or 2, you choose a debloat profile (Light, Standard, or Aggressive).

---

## Debloat Profiles

### Light -- Safe removals only

The most conservative profile. Removes only obvious bloatware apps and disables basic telemetry services.

**AppxPackages removed (Workstation):**
- Candy Crush Saga, Soda Saga, Friends
- Bubble Witch 3 Saga, March of Empires
- Solitaire Collection, 3D Viewer, Mixed Reality Portal
- Paint 3D (not classic Paint), Skype, Your Phone
- Get Help, Tips, Feedback Hub, Office Hub

**Services disabled:**

| OS | Service | Description |
|----|---------|-------------|
| Workstation | DiagTrack | Connected User Experiences and Telemetry |
| Workstation | dmwappushservice | Device Management WAP Push Service |
| Server | DiagTrack | Connected User Experiences and Telemetry |

**Telemetry tasks disabled (both):**
- Application Experience tasks
- Customer Experience Improvement Program tasks
- Autochk, DiskDiagnostic, Feedback, Maps, CloudExperienceHost tasks

### Standard -- Recommended

Adds media/social/Xbox app removal, registry privacy tweaks, and additional service optimization on top of Light.

**Additional AppxPackages removed (Workstation):**
- Groove Music, Movies & TV, People, Maps
- OneNote for Windows 10, Voice Recorder, Alarms
- Bing Weather, Bing News
- Xbox App, Gaming Overlay, Game Overlay, Speech-to-Text Overlay, Identity Provider, TCUI
- Clipchamp

**Additional services disabled:**

| OS | Service | Description | Condition |
|----|---------|-------------|-----------|
| Workstation | SysMain | Superfetch | Only if SSD detected |
| Server | Spooler | Print Spooler | Only if no shared printers |
| Server | Fax | Fax Service | -- |
| Server | bthserv | Bluetooth Support | Only if no Bluetooth hardware |

**Registry tweaks applied (Workstation):**

| Setting | Effect |
|---------|--------|
| DisableWindowsConsumerFeatures | Stops app suggestions and silently installed apps |
| EnableActivityFeed = 0 | Disables timeline/activity history |
| PublishUserActivities = 0 | Disables user activity publishing |

**Server-specific additions:**
- SMB v1 Protocol removal (security risk)
- Server Manager auto-start disabled

### Aggressive -- Maximum cleanup

Adds Cortana/Edge/OneDrive removal, Start Menu Bing search disable, lock screen ads, advertising ID, additional service disabling, and an extended telemetry task sweep on top of Standard.

**Additional AppxPackages removed (Workstation):**
- Microsoft Edge
- OneDrive Sync
- Teams (consumer/personal)
- Cortana

Edge and OneDrive removal requires per-item confirmation due to potential side effects.

**Additional services disabled:**

| OS | Service | Description | Condition |
|----|---------|-------------|-----------|
| Workstation | WSearch | Windows Search Indexing | Warning: slows file search |
| Workstation | BITS | Background Intelligent Transfer | Warning: breaks Windows Update |
| Workstation | Spooler | Print Spooler | Only if no printers detected |
| Server | WerSvc | Windows Error Reporting | -- |
| Server | RemoteRegistry | Remote Registry | Warning: some management tools may need this |

**Additional registry tweaks (Workstation):**

| Setting | Effect |
|---------|--------|
| BingSearchEnabled = 0 | Disables Bing search in Start Menu |
| RotatingLockScreenOverlayEnabled = 0 | Disables lock screen spotlight |
| DisabledByGroupPolicy = 1 (AdvertisingInfo) | Disables advertising ID |

**Additional optional features removed (Server):**
- Internet Explorer 11
- PowerShell v2 Engine (security risk)

**Extended telemetry sweep (Server):**
- AppID, NetTrace, PI, and WindowsUpdate scheduled tasks

---

## Profile Comparison

### Workstation

| Category | Light | Standard | Aggressive |
|----------|:-----:|:--------:|:----------:|
| Bloatware apps (Candy Crush, 3D Viewer, etc.) | Yes | Yes | Yes |
| Media/social apps (Groove, Maps, Xbox, etc.) | -- | Yes | Yes |
| Edge, OneDrive, Cortana, Teams consumer | -- | -- | Yes |
| DiagTrack + WAP Push services | Yes | Yes | Yes |
| SysMain (SSD only) | -- | Yes | Yes |
| WSearch, BITS, Print Spooler | -- | -- | Yes |
| Telemetry scheduled tasks | Yes | Yes | Yes |
| Registry privacy tweaks (consumer features, activity) | -- | Yes | Yes |
| Bing search, lock screen, advertising ID | -- | -- | Yes |

### Server

| Category | Light | Standard | Aggressive |
|----------|:-----:|:--------:|:----------:|
| Xbox AppxPackages | Yes | Yes | Yes |
| Telemetry scheduled tasks | Yes | Yes | Yes |
| DiagTrack service | Yes | Yes | Yes |
| Print Spooler, Fax, Bluetooth services | -- | Yes | Yes |
| WerSvc, Remote Registry | -- | -- | Yes |
| SMB v1 removal | -- | Yes | Yes |
| Server Manager auto-start disabled | -- | Yes | Yes |
| IE 11, PowerShell v2 removal | -- | -- | Yes |
| Extended telemetry task sweep | -- | -- | Yes |

---

## Workstation vs Server

The module auto-detects the OS type from `Win32_OperatingSystem.Caption` and adjusts its behavior:

| Aspect | Workstation | Server |
|--------|------------|--------|
| AppxPackage removal | Full list (14+ Light, 14+ Standard, 4 Aggressive) | Xbox packages only |
| Service targets | DiagTrack, dmwappushservice, SysMain, WSearch, BITS, Spooler | DiagTrack, Spooler, Fax, bthserv, WerSvc, RemoteRegistry |
| Registry tweaks | Consumer features, activity feed, Bing search, lock screen, ads | Server Manager auto-start |
| Optional features | -- | SMB v1, IE 11, PowerShell v2 |
| Telemetry tasks | Standard set | Standard set + extended sweep (Aggressive) |

You can still manually select Workstation (option 1) or Server (option 2) from the menu regardless of detection.

---

## Debloat Analysis (Quick Scan)

Option **[3] Quick Scan** performs a read-only analysis of the system and reports:

- **Removable AppxPackages** -- lists installed packages that could be removed, with estimated sizes
- **Disableable services** -- lists candidate services with their current status/start type
- **Telemetry scheduled tasks** -- lists tasks with enabled/disabled state
- **Optional features** (Server only) -- shows SMB v1, IE, PowerShell v2 status
- **Impact summary** -- SSD detection, total counts, estimated disk savings

Items marked `[x]` are actionable (can be changed). Items marked `[=]` are already in the desired state.

No changes are made. This is useful for auditing a system before deciding which profile to run.

---

## Custom Debloat

Option **[4] Custom Debloat** provides a category picker where you toggle individual categories on/off:

| # | Category | What it does |
|---|----------|-------------|
| 1 | AppxPackage Removal | Remove bloatware and optional Store apps |
| 2 | Service Optimization | Disable non-essential services |
| 3 | Scheduled Task Cleanup | Disable telemetry and diagnostic tasks |
| 4 | Registry Tweaks | Apply privacy and optimization registry settings |
| 5 | Optional Features | Remove legacy/insecure features (SMB v1, IE, PS v2) |
| 6 | Startup Programs | List registry Run key entries, selectively remove |

Toggle categories with their number, `[A]` to select/deselect all, then `[G]` to apply. You still choose a profile (Light/Standard/Aggressive) which controls the scope within each category.

The **Startup Programs** category is interactive -- it lists all entries found in `HKLM` and `HKCU` Run keys and lets you pick which ones to remove by number.

---

## Undo Support

Most debloat operations register undo actions in the session undo stack:

| Change Type | Undoable | Notes |
|-------------|:--------:|-------|
| Service disabled | Yes | Restores original start type and restarts if it was Automatic |
| Registry tweak applied | Yes | Restores previous value, or removes key if it was newly created |
| Scheduled task disabled | Yes | Re-enables the task |
| Optional feature disabled | Yes | Re-enables the feature (may require reboot) |
| Startup entry removed | Yes | Restores the registry Run key value |
| AppxPackage removed | No | Reinstallation is not always possible once removed |
| Windows feature removed (server) | No | Can be re-added manually but not auto-reverted |

To undo changes, use the session undo feature before exiting RackStack. All undo actions are session-scoped -- they are lost when the tool exits.

---

## CLI / Headless Mode

The debloat module supports CLI headless execution via the `-Action Debloat` parameter. The OS type is auto-detected.

```
RackStack.exe -Action Debloat -Tier Standard -Silent
```

**Parameters:**

| Parameter | Values | Default | Description |
|-----------|--------|---------|-------------|
| `-Action` | `Debloat` | -- | Required. Runs the debloat action |
| `-Tier` | `Light`, `Standard`, `Aggressive` | `Standard` | Debloat profile to apply |
| `-Silent` | switch | off | Auto-confirm all prompts |

**Examples:**

```powershell
# Light debloat on a workstation, interactive confirmations
RackStack.exe -Action Debloat -Tier Light

# Aggressive debloat, auto-confirm everything
RackStack.exe -Action Debloat -Tier Aggressive -Silent

# Standard debloat (default tier)
RackStack.exe -Action Debloat

# Quick scan includes debloat analysis alongside health and disk checks
RackStack.exe -Action QuickScan
```

In headless mode, the tool detects whether the system is a Server or Workstation and runs the appropriate debloat path (`Invoke-ServerDebloat` or `Invoke-WorkstationDebloat`) automatically.

---

## Safety

The debloat module includes multiple safeguards to prevent disruption:

**Hardware-aware checks:**
- SysMain (Superfetch) is only disabled if an SSD is detected on the system drive
- Print Spooler is skipped on workstations if real printers are detected
- Print Spooler is skipped on servers if shared printers exist
- Bluetooth service is skipped if Bluetooth hardware is present

**Confirmation gates:**
- Aggressive-tier Edge and OneDrive removal require per-item confirmation
- Custom Debloat requires confirmation before applying selected categories
- Warnings are displayed for services that may break functionality (BITS, WSearch, RemoteRegistry)

**What the module does NOT touch:**
- Windows Defender / Windows Security
- Windows Update service (except BITS in Aggressive, with a warning)
- Active Directory services, DNS, DHCP, or any server role services
- .NET Framework, Visual C++ redistributables, or runtime dependencies
- RMM agents, monitoring agents, or management tools
- Domain Group Policy settings (registry tweaks use local policy paths)
- User data, documents, or profiles
- Critical system services (WMI, RPC, Event Log, Task Scheduler, Cryptographic Services, etc.)
- Network stack services (DHCP Client, DNS Client, NLA, etc.)

**Already-applied detection:**
- Services that are already disabled are skipped
- Registry values that already match the target are skipped
- Features that are not installed/enabled are skipped
- Packages that are not present are skipped

All skipped items appear in the summary count so you can verify nothing was missed unintentionally.
