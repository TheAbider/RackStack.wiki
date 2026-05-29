# CIS Compliance

The Compliance module scores a server against a subset of the CIS Microsoft Windows Server **Level 1** benchmark and writes a graded HTML + JSON report. It is **strictly read-only** — it probes current state and scores it; it never changes a setting. Remediation stays in the existing `Harden` / `Remediate` workflow, and each failing control names the setting that fixes it.

> **New in v1.106.0:** CIS Benchmark compliance scanner.

---

## Table of Contents

- [Accessing the Module](#accessing-the-module)
- [What It Checks](#what-it-checks)
- [Scoring](#scoring)
- [Reports](#reports)
- [CLI / Headless Mode](#cli--headless-mode)
- [Compliance vs. CISScan](#compliance-vs-cisscan)
- [Related](#related)

---

## Accessing the Module

**Menu path:** Configure Server > Operations > `[34]` CIS Compliance Scan (CIS L1)

---

## What It Checks

The control set is **data-driven** (one row per control), so coverage extends by adding rows. v1 ships ~33 CIS L1 controls across these families, each backed by a raw-value probe:

| Section | Examples |
|---------|----------|
| **1.1 Password Policy** | min length ≥ 14, complexity, max/min age, history ≥ 24, no reversible encryption |
| **1.2 Account Lockout** | duration ≥ 15, threshold 1-5, reset counter ≥ 15 |
| **2.3 Security Options** | Guest disabled, Administrator renamed, UAC (EnableLUA / ConsentPrompt / SecureDesktop), LSA anonymous restrictions, LmCompatibilityLevel ≥ 3 |
| **9 Windows Firewall** | Domain/Private/Public profiles enabled, default inbound = Block |
| **Remote Desktop** | NLA required, min encryption level high |
| **17 Audit Policy** | Logon and Credential Validation = Success + Failure |
| **18 System Hardening** | SMBv1 disabled, SMB signing, TLS 1.0/1.1 disabled, Secure Boot, BitLocker, Defender real-time |

Probes (security policy via `secedit`, audit policy via `auditpol`, registry, firewall, SMB, BitLocker, Defender, Secure Boot) run **once** into a shared cache, so 30+ controls don't re-shell-out per row.

---

## Scoring

Each control is graded **Pass / Fail / Manual / Unavailable** and weighted by severity (Critical = 4, High = 3, Medium = 2, Low = 1). The overall percentage = passed-weight ÷ evaluable-weight, mapped to the same A+/A/B/C/D/F ladder as `ServerScore`.

**Manual** (needs human judgement) and **Unavailable** (feature absent or probe blocked, e.g. run without admin) controls are reported separately and **excluded from the denominator** — so a host isn't penalised for a control it can't run. When nothing is evaluable, the grade is **N/A** rather than a misleading F.

> This is a labelled **subset** of CIS L1 — it does not claim full benchmark coverage.

---

## Reports

A per-section HTML report (control table + remediation hints) and a JSON report are written to the Administrators + SYSTEM-only hardened directory (`%ProgramData%\<ToolName>\state\compliance`). Every value interpolated into the HTML is encoded.

---

## CLI / Headless Mode

```powershell
# Read-only CIS L1 scan; prints a graded report and writes HTML + JSON
RackStack.exe -Action CISScan

# JSON to stdout for fleet ingestion
RackStack.exe -Action CISScan -OutputFormat JSON
```

`CISScan` exits **1 when the grade is below C** (percent < 70), so it chains in automation like `ServerScore`.

---

## Compliance vs. CISScan

RackStack has two distinct surfaces:

- **`Compliance`** — an operational roll-up (health + readiness + drift) with no CIS control IDs.
- **`CISScan`** — this module: a CIS L1 benchmark check with named control IDs and severity weighting.

They are independent; `CISScan` is the security-benchmark scan.

---

## Related

- [Drift Detection & Baselines](Drift-Detection)
- [Monitoring Integration](Monitoring-Integration)
- [CLI & Automation](CLI-Automation)
