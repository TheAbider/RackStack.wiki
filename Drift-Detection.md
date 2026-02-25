# Drift Detection & Baselines

RackStack can save full server configuration snapshots as JSON baselines and compare them over time to detect configuration drift.

## Overview

Configuration drift happens when servers gradually diverge from their intended state -- manual changes, failed updates, or undocumented tweaks. The drift detection system captures a complete snapshot of server configuration and lets you compare any two points in time.

## Operations Menu

From the main menu, go to **Operations** → **[12] Drift Detection** to access:

| Option | Description |
|--------|-------------|
| **[1] Check drift against profile** | Compare live server state against a saved configuration profile |
| **[2] Save baseline** | Capture current server state as a JSON baseline |
| **[3] View baselines** | List all saved baselines with timestamps |
| **[4] Compare two baselines** | Diff any two saved baselines side by side |
| **[5] Show trend** | Timeline view of setting changes across all baselines |

## What Gets Captured

Each baseline records:

- **Hostname** and domain membership
- **Timezone** and power plan
- **RDP** and **WinRM** status
- **Firewall** profile states (Domain, Private, Public)
- **Network adapters** with IP addresses
- **Installed Windows features**
- **VM switches** (if Hyper-V installed)

## Baseline Storage

Baselines are saved as JSON files in your app config directory:

```
%USERPROFILE%\.rackstackconfig\baselines\HOSTNAME_20260224_143022.json
```

## Auto-Baseline After Batch Mode

When batch mode completes with changes, a baseline is automatically saved with the description "Auto-saved after batch mode (N changes)". This gives you a known-good reference point after every automated build.

## Comparing Baselines

`Compare-DriftHistory` loads two baseline files and returns a list of changes:

```
Setting              | Baseline 1          | Baseline 2
---------------------|---------------------|--------------------
Timezone             | Eastern Standard    | Pacific Standard
PowerPlan            | High Performance    | Balanced
WinRM                | Enabled             | Disabled
```

## Use Cases

- **Compliance auditing**: Save a baseline after initial build, compare monthly
- **Troubleshooting**: "What changed since this server was working?"
- **Fleet consistency**: Compare baselines across multiple servers
- **Change tracking**: See exactly what batch mode or manual changes did
