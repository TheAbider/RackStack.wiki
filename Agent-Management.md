# Agent Management

RackStack supports installing and managing multiple RMM/MSP agent installers from a single interface.

## Overview

Originally designed for a single agent (Kaseya), the agent management system now supports any number of agents -- each with its own service name, file pattern, install arguments, and verification checks. Common agents include Kaseya, ConnectWise Automate, Datto RMM, NinjaRMM, and others.

## Configuration

### Primary Agent

Configure in `rackstack.config.json` under `AgentInstaller`:

```json
{
    "AgentInstaller": {
        "ToolName": "Kaseya",
        "FolderName": "Agents",
        "FilePattern": "Kaseya.*\\.exe$",
        "ServiceName": "Kaseya Agent*",
        "InstallArgs": "/s /norestart",
        "InstallPaths": ["%ProgramFiles%\\Kaseya"],
        "SuccessExitCodes": [0, 1641, 3010],
        "TimeoutSeconds": 300
    }
}
```

### Additional Agents

Add more agents via the `AdditionalAgents` array:

```json
{
    "AdditionalAgents": [
        {
            "ToolName": "ConnectWise Automate",
            "FolderName": "Agents",
            "FilePattern": "Automate.*\\.msi$",
            "ServiceName": "LTService",
            "InstallArgs": "/quiet /norestart",
            "InstallPaths": ["C:\\Windows\\LTSvc"],
            "SuccessExitCodes": [0],
            "TimeoutSeconds": 300
        },
        {
            "ToolName": "Datto RMM",
            "FolderName": "Agents",
            "FilePattern": "DattoRMM.*\\.exe$",
            "ServiceName": "CagService",
            "InstallArgs": "/s",
            "InstallPaths": ["C:\\Program Files (x86)\\CentraStage"],
            "SuccessExitCodes": [0],
            "TimeoutSeconds": 300
        }
    ]
}
```

## Agent Management Menu

When multiple agents are configured, the menu (**Tools & Utilities** → **Agent Management**) shows:

```
  ╔════════════════════════════════════════════════════════════════════════╗
  ║                         AGENT MANAGEMENT                             ║
  ╚════════════════════════════════════════════════════════════════════════╝

  Agent Status:
    Kaseya              : INSTALLED (service running)
    ConnectWise Automate : NOT INSTALLED
    Datto RMM           : NOT INSTALLED

  [1] Install Kaseya
  [2] Install ConnectWise Automate
  [3] Install Datto RMM
  [A] Install all missing agents
  [0] Back
```

When only one agent is configured, it falls back to the original single-agent installer flow.

## Batch Mode

### New `InstallAgents` Array

Specify which agents to install by ToolName:

```json
{
    "ConfigType": "HOST",
    "InstallAgents": ["Kaseya", "ConnectWise Automate"]
}
```

### Backward Compatibility

The original boolean `InstallAgent` still works and installs the primary agent:

```json
{
    "InstallAgent": true
}
```

### Idempotency

Batch mode checks if each agent is already installed (via service detection and install path checks) before attempting installation. Re-running the same config safely skips already-installed agents.

## Config Fields Reference

| Field | Description |
|-------|-------------|
| `ToolName` | Display name shown in menus and messages |
| `FolderName` | Subfolder on file server where installers live |
| `FilePattern` | Regex to match installer filename |
| `ServiceName` | Windows service name (wildcards supported) |
| `InstallArgs` | Silent install command-line arguments |
| `InstallPaths` | Directories to verify installation |
| `SuccessExitCodes` | Exit codes that indicate success |
| `TimeoutSeconds` | Max wait time for installer |
