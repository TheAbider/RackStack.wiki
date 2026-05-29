# Windows Admin Center

The Windows Admin Center module installs and configures the WAC gateway on a host — Microsoft's browser-based management surface. RackStack installs **no unverified binary**: the MSI (operator-staged, or an opt-in download from Microsoft's official `aka.ms` URL) must pass an Authenticode check before it runs.

> **New in v1.108.0:** Windows Admin Center gateway module.

---

## Table of Contents

- [Accessing the Module](#accessing-the-module)
- [Menu Options](#menu-options)
- [Installing the Gateway](#installing-the-gateway)
- [CLI / Headless Mode](#cli--headless-mode)
- [Security](#security)
- [Scope](#scope)
- [Related](#related)

---

## Accessing the Module

**Menu path:** Configure Server > Roles & Features > `[13]` Windows Admin Center (WAC)

The submenu shows whether the gateway is installed and running.

---

## Menu Options

| Option | Description |
|--------|-------------|
| **[1] Install Windows Admin Center** | Verify + install the WAC MSI, bind a port + TLS certificate, open the firewall. Reversible / Dry-Run-aware. |
| **[2] Show Status** | Service state, gateway port, listening state, and the gateway URL. |
| **[3] Uninstall** | Reversible removal (`msiexec /x`). |

---

## Installing the Gateway

1. **MSI source** — provide a local path to the WAC MSI (the default; works air-gapped), or leave it blank to download from Microsoft's official `https://aka.ms/WACDownload` (you must confirm).
2. **Verification** — in **both** cases the MSI must pass an Authenticode check (signature **Valid** and signed by `O=Microsoft Corporation`) before `msiexec` runs. An optional SHA-256 pin can lock a specific version. A failed check deletes any downloaded file and refuses to install.
3. **Port** — default `443`; `6516` is offered as the common alternative.
4. **Certificate** — pick an existing `LocalMachine\My` certificate with a private key and Server-Authentication EKU, or let the installer generate a self-signed certificate.
5. **Firewall** — the chosen TCP port is opened inbound on the Domain + Private profiles (reversible; the undo removes only the rule RackStack created).

Reboot codes (`3010` / `1641`) are treated as success with a "restart required" notice. The gateway is then reachable at `https://<host>:<port>`.

---

## CLI / Headless Mode

```powershell
# Read-only gateway status (JSON-aware)
RackStack.exe -Action WACStatus -OutputFormat JSON

# Install / configure (interactive on console; reports status in JSON mode)
RackStack.exe -Action WACSetup
```

`WACStatus` reports `Installed`, `ServiceStatus`, `Port`, and `PortListening`.

---

## Security

- **No unverified binary is executed** — the Authenticode-Microsoft gate is mandatory for every source, and is **re-verified inside the Dry-Run commit step** so a file swapped between preview and apply cannot slip through.
- The install is reversible: the undo runs `msiexec /x` (product code resolved from the registry) and removes the firewall rule RackStack opened.
- `msiexec` arguments are passed as a discrete array (no injection); operator MSI paths are validated (rooted, `.msi`, no traversal or symlink/junction).
- No secrets are collected — WAC uses Windows / Azure AD authentication.

---

## Scope

This release is a clean **local gateway** install. Extension management, Azure-connected / Arc-integrated WAC, and post-install certificate re-binding automation are out of scope (WAC's packaging direction is shifting). Managed-node readiness is covered separately by the `WACConnectivityAudit` action.

---

## Related

- [CLI & Automation](CLI-Automation)
- [Monitoring Integration](Monitoring-Integration)
