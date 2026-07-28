# RackStack

**The PowerShell toolkit that turns bare metal into production-ready Windows Servers.**

RackStack is a menu-driven PowerShell tool that automates everything between "Windows is installed" and "server is in production." Think of it as **sconfig for the modern era** -- network configuration, Hyper-V deployment, storage backends (iSCSI, FC, S2D, SMB3, NVMe-oF), domain join, server role templates, AD DS promotion, licensing, VM creation, health monitoring, drift detection, performance trending, and batch automation -- all through an interactive console UI with undo support, transaction rollback, and audit logging.

Built for MSPs, sysadmins, and infrastructure teams who build servers repeatedly and want it done right every time.

---

## Getting Started

1. Download `RackStack.exe` from the [latest release](https://github.com/TheAbider/RackStack/releases/latest)
2. Drop it on your server and run as Administrator
3. On first launch, the setup wizard walks you through configuring your environment

For pre-configuration, download `rackstack.config.example.json`, rename to `rackstack.config.json`, fill in your values, and place alongside the exe. A legacy `defaults.json` from an earlier version is still read automatically when no `rackstack.config.json` exists.

---

## Wiki Contents

### Configuration
- **[Configuration Guide](Configuration)** -- `rackstack.config.json` reference, all configurable options
- **[Batch Mode](Batch-Mode)** -- Automated server configuration from a JSON config file

### Guides
- **[File Server Setup](File-Server-Setup)** -- Set up your own ISO/VHD/agent file server for RackStack downloads
- **[VHD Preparation](VHD-Preparation)** -- Windows Sysprep and Linux cloud-init template guides
- **[Storage Manager](Storage-Manager)** -- Host storage initialization, Defender exclusions, VHD management
- **[Storage Backends](Storage-Backends)** -- iSCSI, Fibre Channel, S2D, SMB3, NVMe-oF, and Local storage
- **[Cluster Management](Cluster-Management)** -- Cluster creation, dashboard, drain/resume, checkpoints, CSVs
- **[Hyper-V Replica](Hyper-V-Replica)** -- VM replication, failover, and disaster recovery
- **[Configuration Export](Configuration-Export)** -- Export configs, save/load profiles, drift detection
- **[Drift Detection & Baselines](Drift-Detection)** -- Save configuration baselines, compare snapshots, track changes over time
- **[Health Monitoring & Trends](Health-Monitoring)** -- Expanded health dashboard, performance snapshots, trend reports with "days until full" estimates
- **[Agent Management](Agent-Management)** -- Multi-agent installer support, status monitoring, batch install
- **[Server Role Templates](Server-Role-Templates)** -- 10 built-in role templates plus custom templates
- **[AD DS Promotion](AD-DS-Promotion)** -- Domain Controller promotion wizards (New Forest, Additional DC, RODC)
- **[CLI & Automation](CLI-Automation)** -- Headless mode, one-liner deployment, Ansible/RMM integration, exit codes
- **[Monitoring Integration](Monitoring-Integration)** -- SCOM, Zabbix, PRTG integration, HealthDashboard, fleet scanning
- **[System Debloat](System-Debloat)** -- Remove bloatware, disable telemetry, optimize services (Light/Standard/Aggressive profiles)
- **[Windows Admin Center](Windows-Admin-Center)** -- Install + configure the WAC gateway (Authenticode-verified MSI, port, TLS certificate, firewall)

### Security Operations
The connected security-operations arc — authentication, gateway, posture, and log shipping:
- **[NPS & RADIUS](NPS-RADIUS)** -- Network Policy Server for 802.1X / VPN authentication, RADIUS clients, config backup/restore
- **[Always-On VPN](Always-On-VPN)** -- RRAS VPN gateway, RADIUS-to-NPS auth, device/user-tunnel ProfileXML generation
- **[CIS Compliance](CIS-Compliance)** -- Read-only CIS Windows Server L1 benchmark scan, severity-weighted score, HTML/JSON report
- **[SIEM Forwarder](SIEM-Forwarder)** -- Windows Event Forwarding, Splunk/Winlogbeat config, Sentinel-via-Arc readiness

### Runbooks
- **[VM Deployment](Runbook-VM-Deployment)** -- Multi-VM queue-based deployment workflow
- **[Host Migration](Runbook-Host-Migration)** -- Cluster node drain, replace, and resume
- **[HA iSCSI with MPIO](Runbook-HA-iSCSI)** -- Dual-path SAN setup with multipath I/O

### Troubleshooting
- **[Troubleshooting Guide](Troubleshooting)** -- VM deployment, iSCSI/SAN, MPIO, storage backends, cluster, role templates, AD DS, Hyper-V Replica, network diagnostics
- **[Error Codes](Error-Codes)** -- Structured RS-XXXX error codes with cause and resolution
- **[Antivirus Detections](Antivirus-Detections)** -- Why ML engines flag the EXE, how to verify a release is genuine, and how to run the tool without the packed binary

---

## Requirements

- **PowerShell 5.1+** (ships with Server 2016+; for older servers use `Install-Prerequisites.ps1` for WMF 5.1)
- **Windows Server 2008 R2 SP1 through 2025** (also runs on Windows 10/11 for dev/testing)
- **Administrator privileges** (auto-elevates if needed)

## Links

- [GitHub Repository](https://github.com/TheAbider/RackStack)
- [Releases](https://github.com/TheAbider/RackStack/releases)
- [Changelog](https://github.com/TheAbider/RackStack/blob/master/Changelog.md)
- [Contributing](https://github.com/TheAbider/RackStack/blob/master/CONTRIBUTING.md)
