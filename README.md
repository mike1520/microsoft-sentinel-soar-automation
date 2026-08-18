# Lab 5 — Microsoft Sentinel SOAR Automation Capstone

## Overview
This capstone completes a five-lab Microsoft security operations series by adding automated triage to the Defender XDR and Microsoft Sentinel workflow.

## Environment
- Microsoft Defender for Endpoint Plan 2
- Microsoft Defender XDR
- Microsoft Sentinel
- Log Analytics workspace: `law-sc200-lab`
- Windows 11 endpoint: `VM-SC200-WIN11`

## Objective
Automatically add the tag `SOAR-Lab` to matching Sentinel incidents.

## End-to-end architecture
```text
Windows endpoint
  -> Defender for Endpoint
  -> Custom PowerShell detection
  -> Defender alert
  -> Microsoft Sentinel
  -> Scheduled analytics rule
  -> Sentinel incident
  -> Incident update / alert added
  -> Automation rule
  -> SOAR-Lab tag
```

## Controlled test
```powershell
powershell.exe -ExecutionPolicy Bypass -Command "Write-Output 'SC200 Lab 5 SOAR retest'"
```

## Final automation rule
- **Name:** `PowerShell Incident Auto-Triage Update`
- **Trigger:** When incident is updated
- **Condition:** Analytic rule name contains `Defender PowerShell Alert Correlation`
- **State-change condition:** Alert added
- **Action:** Add tag `SOAR-Lab`

## Validation
The final incident queue showed a `Defender PowerShell Alert Correlation` incident with the `SOAR-Lab` tag applied automatically.

## Five-lab progression
1. Endpoint foundation
2. Investigation and response
3. KQL threat hunting and detection engineering
4. Sentinel integration
5. SOAR automation

## Key takeaway
A rule that looks correct is not enough. The trigger must fire when the required context actually exists.

## Evidence
See `screenshots/` for:
- automation rule configuration
- final update-triggered rule
- successful automated `SOAR-Lab` tag

All activity was performed in an authorized lab environment.
