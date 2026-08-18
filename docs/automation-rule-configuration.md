# Automation Rule Configuration

## Final active rule
- Name: **PowerShell Incident Auto-Triage Update**
- Workspace: `law-sc200-lab`
- Trigger: **When incident is updated**
- Condition: Analytic rule name contains `Defender PowerShell Alert Correlation`
- State-change condition: **Alert added**
- Action: **Add tag `SOAR-Lab`**
- Status: **Active**

## Why it changed
The first version triggered **when incident is created**, but the expected tag did not appear. The revised rule waited for the incident to be updated with a matching alert, then added the tag automatically.

```text
Incident created
   ↓
Matching alert added
   ↓
Incident updated
   ↓
Automation rule fires
   ↓
SOAR-Lab tag added
```
