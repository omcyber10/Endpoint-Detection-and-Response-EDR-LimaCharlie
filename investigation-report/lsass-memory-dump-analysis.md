# LSASS Memory Dump Investigation Report

## Incident Summary

A suspicious credential dumping attempt was detected on the Windows endpoint using rundll32.exe and comsvcs.dll MiniDump functionality.

The activity attempted to dump LSASS process memory into:

```text
C:\Windows\Temp\lsass.dmp
```

This behavior is commonly associated with credential theft techniques used by attackers.

---

# Detection Information

## Detection Name

LSASS Dump Keyword In CommandLine

## Severity

High

## MITRE ATT&CK Technique

T1003.001 — OS Credential Dumping: LSASS Memory

---

# Suspicious Command

```powershell
rundll32.exe C:\Windows\System32\comsvcs.dll, MiniDump 1436 C:\Windows\Temp\lsass.dmp full
```

---

# Findings

The behavior strongly matched known credential dumping activity patterns.

Indicators observed:
- Suspicious command-line arguments
- PowerShell spawning rundll32.exe
- Credential dumping behavior
- Creation of lsass.dmp

---

# Recommendations

- Isolate affected endpoint
- Review PowerShell execution logs
- Reset compromised credentials
- Conduct organization-wide threat hunting

---

# Conclusion

The project successfully demonstrated how EDR platforms identify and investigate LSASS credential dumping attempts using behavioral telemetry and detection logic.