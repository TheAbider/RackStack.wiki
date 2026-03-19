# Health Monitoring & Performance Trends

RackStack provides real-time health monitoring, performance snapshots, and trend reporting with capacity planning estimates.

## Health Dashboard

The System Health Check (**Tools & Utilities** → **System Health Check**) shows real-time server health across 10 sections:

### Original Sections
- **System Information** -- hostname, OS, version, uptime
- **CPU** -- processor model, cores, current load with color-coded thresholds
- **Memory** -- total, used, free with percentage
- **Disk Space** -- per-drive capacity and usage
- **Network Adapters** -- active NICs with IP and speed
- **Key Services** -- Windows Update, WinRM, Hyper-V, RDP status

### New Sections (v1.7.0+)
- **Disk I/O Latency** -- per-physical-disk read/write latency (green <10ms, yellow 10-20ms, red >20ms)
- **NIC Error Counters** -- InErrors, OutErrors, InDiscards per adapter (any errors = yellow)
- **Memory Pressure** -- Pages/sec (warn >1000) and Available MBytes (red <500MB, yellow <2000MB)
- **Hyper-V Guest Health** -- per-running-VM heartbeat status, CPU count, and RAM assigned (only shown when Hyper-V is installed)
- **Top 5 CPU Processes** -- highest CPU consumers with working set memory

### v1.80.0+ Sections
- **Event Log Capacity** -- Application, System, Security log capacity utilization. Flags logs >=90% full that may stop recording events.

All sections are mirrored in the **HTML Health Report** for offline review and sharing.

## Performance Snapshots

From **Operations** menu:

| Option | Description |
|--------|-------------|
| **[13] Save Performance Snapshot** | Capture current metrics as JSON |
| **[14] Generate Trend Report** | Create HTML report from saved snapshots |
| **[15] Collect Metrics (Interval)** | Automated collection at intervals |

### What Gets Captured

Each snapshot records:
- CPU usage percentage
- Memory total, free, and used percentage
- Per-disk drive letter, total size, free space, and used percentage
- Network adapter bytes sent/received and error counts

### Snapshot Storage

```
%USERPROFILE%\.rackstackconfig\metrics\HOSTNAME_20260224_143022.json
```

## Trend Reports

`Export-HTMLTrendReport` generates a self-contained HTML file with:

- **CSS-based bar charts** (no external JavaScript dependencies)
- **CPU and memory usage over time**
- **Per-disk capacity trends**
- **"Days until full" estimates** based on consumption rate between first and last snapshot
- **Network throughput and error rates**

### Capacity Planning

The "days until full" calculation compares disk usage between the oldest and newest snapshot in the set. If consumption is increasing, it extrapolates to estimate when each drive will reach capacity -- useful for planning storage expansions before they become emergencies.

## Interval Collection

`Start-MetricCollection` automates snapshot collection:

- **Default**: Every 5 minutes for 1 hour (12 snapshots)
- **Customizable**: Specify interval and duration
- **Background-friendly**: Runs in the foreground with progress display

### Typical Workflow

```
1. Start metric collection (15 min intervals, 4 hours)
2. Let it run during business hours
3. Generate trend report
4. Review capacity estimates and identify bottlenecks
```

## ServerScore — Unified Health Grade

`ServerScore` (v1.84.0+) provides a single 0-100 health score with letter grade (A+ through F). It combines seven dimensions:

| Component | Weight | What It Measures |
|-----------|--------|------------------|
| CPU | 15 | Processor utilization |
| Memory | 15 | Physical memory pressure |
| Disk | 20 | Volume capacity across all drives |
| Security | 20 | Hardening posture (firewall, Defender, protocols) |
| Events | 10 | Critical/error events in last 24h |
| Uptime | 10 | Days since last reboot |
| Network | 10 | NIC errors and adapter status |

```powershell
# Single server
.\RackStack.exe -Action ServerScore -OutputFormat JSON -Silent

# Fleet: save scores to shared directory, then aggregate
.\RackStack.exe -Action ServerScore -OutputFormat JSON -Silent > "\\share\health\$env:COMPUTERNAME.json"
.\RackStack.exe -Action FleetReport -Config "\\share\health" -OutputFormat JSON
```

See also: [Monitoring Integration](Monitoring-Integration) for SCOM/Zabbix/PRTG integration patterns.

## Log Collection

Performance snapshots double as lightweight log collection -- each snapshot is a timestamped JSON document that can be aggregated across servers for fleet-wide monitoring. Export snapshots from multiple hosts and compare them side by side using the trend report generator.
